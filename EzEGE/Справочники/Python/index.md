# Справочник по Python для ЕГЭ по информатике

> Полезные шаблоны для решения заданий [находятся здесь](Шаблоны/index.md)

## Запуск и базовый ввод-вывод

```python
n = int(input())
values = list(map(int, input().split()))
print(n, values)
```

- `input()` читает строку; `int()` преобразует её в целое число.
- `split()` делит строку по пробельным символам.
- `map(int, ...)` преобразует элементы, `list(...)` сохраняет их в список.
- Для файлов используйте `open("имя.txt", encoding="utf-8")` и контекстный менеджер `with`.

## Типы и операции

- Целые числа: `int`; вещественные числа: `float`; строки: `str`; логические значения: `bool`.
- `+`, `-`, `*`, `/`; целочисленное деление `//`; остаток `%`; степень `**`.
- Сравнения: `==`, `!=`, `<`, `<=`, `>`, `>=`.
- Логические операции: `and`, `or`, `not`.

## Условия и циклы

```python
if condition:
    ...
elif another_condition:
    ...
else:
    ...

for i in range(start, stop):
    ...

while condition:
    ...
```

`range(start, stop)` не включает `stop`. Проверяйте границы циклов и условие завершения `while`.

## Строки и списки

- Индексация начинается с нуля; отрицательные индексы отсчитываются с конца.
- Срез `s[a:b]` включает `a`, но не включает `b`.
- Методы строк: `split`, `strip`, `find`, `count`, `replace`.
- Методы списков: `append`, `sort`; функции `len`, `sum`, `min`, `max`, `sorted`.
- Перебор соседних элементов требует корректных индексов: для пар `a[i]`, `a[i + 1]` используйте диапазон до `len(a) - 1`.

## Множества и словари

- Множество `set` хранит уникальные элементы; проверка `x in values` обычно быстрая.
- Словарь `dict` хранит пары «ключ: значение» и подходит для подсчёта частот.

```python
frequency = {}
for item in items:
    frequency[item] = frequency.get(item, 0) + 1
```

## Функции и рекурсия

```python
def solve(x):
    return x * 2
```

- Функция объявляется через `def`; результат возвращается через `return`.
- Рекурсивная функция должна иметь базовый случай.
- При повторных вычислениях применяйте кэширование или заменяйте рекурсию циклом/динамическим программированием.

## Перебор и подсчёт

```python
count = 0
for x in range(left, right + 1):
    if condition(x):
        count += 1
```

- Проверяйте, включены ли левая и правая границы в условие.
- Для небольшого пространства вариантов можно использовать вложенные циклы.
- При подсчёте пар определите, важен ли порядок и разрешены ли совпадающие элементы.

## Полезные встроенные функции

Встроенные функции доступны сразу: их не нужно импортировать. Полный список и точное поведение каждой функции — в [официальной документации Python: Built-in Functions](https://docs.python.org/3/library/functions.html).

### Ввод, преобразование и вывод

| Функция | Для чего полезна | Пример |
|---|---|---|
| [`input()`](https://docs.python.org/3/library/functions.html#input) | Считывает строку из ввода | `s = input()` |
| [`print()`](https://docs.python.org/3/library/functions.html#print) | Выводит значения | `print(answer)` |
| [`int()`](https://docs.python.org/3/library/functions.html#int) | Преобразует значение в целое число | `n = int("42")` |
| [`float()`](https://docs.python.org/3/library/functions.html#float) | Преобразует значение в число с плавающей точкой | `x = float("2.5")` |
| [`str()`](https://docs.python.org/3/library/functions.html#func-str) | Создаёт строковое представление | `s = str(42)` |
| [`open()`](https://docs.python.org/3/library/functions.html#open) | Открывает файл для чтения или записи | `open("data.txt", encoding="utf-8")` |

`input()` всегда возвращает строку. Для чтения нескольких целых чисел из одной строки используйте `list(map(int, input().split()))`.

### Числа и проверки

| Функция | Для чего полезна | Пример |
|---|---|---|
| [`abs(x)`](https://docs.python.org/3/library/functions.html#abs) | Модуль числа | `abs(-7) == 7` |
| [`divmod(a, b)`](https://docs.python.org/3/library/functions.html#divmod) | Частное и остаток одним вызовом | `divmod(17, 5) == (3, 2)` |
| [`pow(a, b)`](https://docs.python.org/3/library/functions.html#pow) | Возведение в степень | `pow(2, 10) == 1024` |
| [`all(iterable)`](https://docs.python.org/3/library/functions.html#all) | Проверяет, что все элементы истинны | `all(x > 0 for x in data)` |
| [`any(iterable)`](https://docs.python.org/3/library/functions.html#any) | Проверяет, что хотя бы один элемент истинен | `any(x == target for x in data)` |

### Последовательности и перебор

| Функция | Для чего полезна | Пример |
|---|---|---|
| [`len(x)`](https://docs.python.org/3/library/functions.html#len) | Длина строки, списка или другого контейнера | `len(data)` |
| [`range(start, stop, step)`](https://docs.python.org/3/library/functions.html#func-range) | Целочисленный диапазон для цикла | `range(1, n + 1)` |
| [`enumerate(iterable)`](https://docs.python.org/3/library/functions.html#enumerate) | Перебор элементов вместе с индексом | `for i, value in enumerate(data): ...` |
| [`zip(a, b)`](https://docs.python.org/3/library/functions.html#zip) | Совместный перебор последовательностей | `for x, y in zip(a, b): ...` |
| [`map(function, iterable)`](https://docs.python.org/3/library/functions.html#map) | Применяет функцию к каждому элементу | `list(map(int, parts))` |
| [`filter(function, iterable)`](https://docs.python.org/3/library/functions.html#filter) | Оставляет элементы, прошедшие проверку | `list(filter(is_valid, data))` |

В Python 3 `map()` и `filter()` возвращают итераторы, поэтому для списка их оборачивают в `list()`. `zip()` останавливается по самой короткой последовательности. Правая граница `range()` не включается.

### Подсчёт и сортировка

| Функция | Для чего полезна | Пример |
|---|---|---|
| [`sum(iterable)`](https://docs.python.org/3/library/functions.html#sum) | Сумма элементов | `sum(data)` |
| [`min(iterable)`](https://docs.python.org/3/library/functions.html#min) | Минимальный элемент | `min(data)` |
| [`max(iterable)`](https://docs.python.org/3/library/functions.html#max) | Максимальный элемент | `max(data)` |
| [`sorted(iterable)`](https://docs.python.org/3/library/functions.html#sorted) | Создаёт новый отсортированный список | `ordered = sorted(data)` |
| [`bin(x)`](https://docs.python.org/3/library/functions.html#bin) | Строка с двоичной записью целого числа | `bin(13) == "0b1101"` |
| [`ord(c)`](https://docs.python.org/3/library/functions.html#ord) | Код Unicode-символа | `ord("A")` |
| [`chr(n)`](https://docs.python.org/3/library/functions.html#chr) | Символ по коду Unicode | `chr(65) == "A"` |

`sorted()` не меняет исходную последовательность; метод `list.sort()` сортирует список на месте.

## Полезные модули стандартной библиотеки

Модули ниже входят в стандартную библиотеку Python — отдельно устанавливать их не нужно. Полный каталог доступен в [официальной документации Python: Library Reference](https://docs.python.org/3/library/).

### `itertools` — комбинаторика и эффективный перебор

Документация: [`itertools`](https://docs.python.org/3/library/itertools.html).

- `product()` — декартово произведение, удобно для перебора слов фиксированной длины.
- `permutations()` — размещения, где порядок важен.
- `combinations()` — сочетания, где порядок не важен.
- `combinations_with_replacement()` — сочетания с повторениями.
- `accumulate()` — накопительные суммы или другие накопительные операции.

```python
from itertools import product

for digits in product("012", repeat=3):
    word = "".join(digits)
```

Функции возвращают итераторы. Перед применением проверяйте, не слишком ли велико число перебираемых вариантов.

### `math` — математические функции

Документация: [`math`](https://docs.python.org/3/library/math.html).

- `gcd(a, b)` — наибольший общий делитель.
- `lcm(a, b)` — наименьшее общее кратное.
- `isqrt(n)` — целый квадратный корень без погрешности `float`.
- `factorial(n)` — факториал.
- `comb(n, k)` и `perm(n, k)` — число сочетаний и размещений.
- `ceil(x)` и `floor(x)` — округление вверх и вниз.

```python
from math import gcd, isqrt

print(gcd(84, 30))   # 6
print(isqrt(50))     # 7
```

Для проверки делителей `n` достаточно перебирать числа до `isqrt(n)` включительно. Учитывайте, что аргумент `isqrt()` должен быть неотрицательным целым числом.

### `collections` — счётчики и очереди

Документация: [`collections`](https://docs.python.org/3/library/collections.html).

- `Counter` — подсчёт частот элементов.
- `deque` — очередь с быстрым добавлением и удалением с обоих концов.
- `defaultdict` — словарь со значением по умолчанию для нового ключа.

```python
from collections import Counter, deque

frequency = Counter("абракадабра")
queue = deque([1, 2, 3])
queue.append(4)
first = queue.popleft()
```

Для обычного подсчёта частот часто достаточно словаря и метода `get()`.

### `functools` — кэширование рекурсии

Документация: [`functools`](https://docs.python.org/3/library/functools.html).

`cache` и `lru_cache` сохраняют результаты вызовов функции и помогают избежать повторных вычислений в рекурсии.

```python
from functools import lru_cache

@lru_cache(None)
def ways(n):
    if n < 2:
        return 1
    return ways(n - 1) + ways(n - 2)
```

Кэшируйте только функции, результат которых полностью определяется аргументами. Кэширование не устраняет ограничение глубины рекурсии.

### `re` — поиск шаблонов в строках

Документация: [`re`](https://docs.python.org/3/library/re.html).

- `findall()` — находит все совпадения.
- `search()` — ищет первое совпадение в строке.
- `sub()` — заменяет совпадения.

```python
import re

numbers = re.findall(r"\d+", "значения: 12, 305 и 7")
```

Для регулярных выражений обычно используют raw-строки вида `r"\d+"`. Если достаточно обычных методов строк (`split`, `find`, `count`), регулярное выражение не требуется.

### `bisect` — двоичный поиск в отсортированном списке

Документация: [`bisect`](https://docs.python.org/3/library/bisect.html).

`bisect_left()` и `bisect_right()` находят позицию вставки значения в уже отсортированный список. Подходит для поиска границ диапазона и подсчёта элементов, но не заменяет сортировку: список должен быть отсортирован.

### `heapq` — приоритетная очередь

Документация: [`heapq`](https://docs.python.org/3/library/heapq.html).

`heapify()`, `heappush()` и `heappop()` поддерживают кучу, из которой удобно многократно извлекать наименьший элемент. Для простых задач ЕГЭ обычно достаточно `min()` и сортировки; куча нужна, когда требуется много раз добавлять и извлекать элементы.

### `csv` — чтение табличных файлов

Документация: [`csv`](https://docs.python.org/3/library/csv.html).

Модуль помогает читать CSV, если в условии дан именно такой файл. Уточните разделитель и формат заголовка; для обычных текстовых файлов с числами чаще достаточно `open()` и `split()`.

### `ipaddress` — IP-адреса и сети

Документация: [`ipaddress`](https://docs.python.org/3/library/ipaddress.html).

Классы `IPv4Address` и `IPv4Network` помогают проверять IPv4-адреса, маски и принадлежность адреса сети. При подсчёте узлов учитывайте, спрашивает ли задача об адресах сети в целом или только об адресах хостов.



## Что выбирать на ЕГЭ

- Предпочитайте встроенные функции и стандартную библиотеку; внешние пакеты обычно не нужны.
- Для небольшого перебора используйте простой цикл, чтобы условие решения оставалось понятным.
- Перед применением библиотеки проверьте доступность модуля в среде, где будет запускаться решение.
- Сверяйте версию Python: некоторые функции появляются только в новых версиях.

## Работа с файлами

```python
with open("data.txt", encoding="utf-8") as file:
    numbers = [int(line) for line in file]
```

Если файл содержит несколько чисел в строке, сначала прочитайте весь текст, затем разделите его через `split()`.

## Тестирование и частые ошибки

1. Проверить минимальный и максимальный вход.
2. Добавить тест с одним элементом, повторяющимися значениями и пустой последовательностью, если она допустима.
3. Проверить ответ вручную на маленьком примере.
4. Следить за отступами, типами данных и порядком операций.
5. Не забывать, что правая граница `range` исключается.
