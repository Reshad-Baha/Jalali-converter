# Afghanistan Jalali (Solar Hijri) Date Converter for Django

A lightweight utility for converting timezone-aware Gregorian `DateTimeField` values in Django into readable Solar Hijri (Jalali) dates using Afghanistan's standard Dari month names (`حمل` through `حوت`) and Eastern Arabic numerals.

## Features
- Converts Gregorian timestamps to the Solar Hijri (Jalali) calendar
- Uses standard Afghan Dari month names (`حمل`، `ثور`، `جوزا`، `سرطان`، `اسد`، `سنبله`، `میزان`، `عقرب`، `قوس`، `جدی`، `دلو`، `حوت`)
- Converts English digits (`0`–`9`) to Eastern Arabic numerals (`٠`–`٩`)
- Respects Django's local timezone setting (`TIME_ZONE = 'Asia/Kabul'`)
- Formats hours and minutes with leading zeros (e.g., `٢٥ قوس ١٤٠٥, ساعت ١١:٣٠`)
- Ready to expose on Django models for both templates and the admin panel

## Setup

1. Set Afghanistan's timezone in `settings.py`:

```python
TIME_ZONE = 'Asia/Kabul'
USE_TZ = True
```

2. Add `jalali_converter` and `arabic_numbers_converter` next to your `jalali` module:

```python
from . import jalali
from django.utils import timezone


def arabic_numbers_converter(mystr):
    numbers = {
        '0': '٠',
        '1': '١',
        '2': '٢',
        '3': '٣',
        '4': '٤',
        '5': '٥',
        '6': '٦',
        '7': '٧',
        '8': '٨',
        '9': '٩',
    }
    for e, a in numbers.items():
        mystr = mystr.replace(e, a)
    return mystr


def jalali_converter(time):
    jmonths = ['حمل', 'ثور', 'جوزا', 'سرطان', 'اسد', 'سنبله', 'میزان', 'عقرب', 'قوس', 'جدی', 'دلو', 'حوت']

    time = timezone.localtime(time)

    time_to_str = '{},{},{}'.format(time.year, time.month, time.day)
    time_to_tuple = jalali.Gregorian(time_to_str).persian_tuple()
    time_to_list = list(time_to_tuple)

    for index, month in enumerate(jmonths):
        if time_to_list[1] == index + 1:
            time_to_list[1] = month
            break

    output = '{} {} {}, ساعت {:02d}:{:02d}'.format(
        time_to_list[2],
        time_to_list[1],
        time_to_list[0],
        time.hour,
        time.minute,
    )
    return arabic_numbers_converter(output)
```

## Usage

Expose the converter as a method on your model:

```python
from django.db import models
from extensions.utils import jalali_converter


class Article(models.Model):
    publish = models.DateTimeField()

    def jpublish(self):
        return jalali_converter(self.publish)

    jpublish.short_description = 'زمان انتشار'
```

Render it directly in a Django template:

```html
{{ article.jpublish }}
```

## also you can use

```python
>>> import jalali

>>> jalali.Persian('1393-1-11').gregorian_string()
'2014-3-31'
>>> jalali.Persian(1393, 1, 11).gregorian_datetime()
datetime.date(2014, 3, 31)
>>> jalali.Persian('1393/1/11').gregorian_string("{}/{}/{}")
'2014/3/31'
>>> jalali.Persian((1393, 1, 11)).gregorian_tuple()
(2014, 3, 31)

>>> jalali.Gregorian('2014-3-31').persian_string()
'1393-1-11'
>>> jalali.Gregorian('2014,03,31').persian_tuple()
(1393, 1, 11)
>>> jalali.Gregorian(2014, 3, 31).persian_string("{0}")
'1393'
```
