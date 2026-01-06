Generally, WeeWX is locale aware. It will emit reports using the local
formatting conventions for date, times, and values. However, it's worth noting
that the convention can vary from operating system to operating system. For
example, consider the following short program:

```python
# Program test_time.py
import time, locale

locale.setlocale(locale.LC_ALL, '')
print(time.strftime('%b %a', time.localtime(1286128800)))
```
This prints the abbreviations for October and Sunday. Here's the results in
a US locale:

```shell
LANG=en_US.UTF-8 python test_time.py
Oct Sun
```

However, if run against a German locale, the results depend on the operating
system. Under Ubuntu (Linux-based), you get

```shell
LANG=de_DE-UTF-8 python test_time.py
Okt So
```

But under macOS (BSD-based), you get
```shell
LANG=de_DE-UTF-8 python test_time.py
Okt. So.
```

Note the extra periods ('.'). This can make it challenging to write test suites
that are OS-independent.
