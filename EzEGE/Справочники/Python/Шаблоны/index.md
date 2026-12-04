## Шаблоны Python для заданий ЕГЭ

Это заготовки, а не готовые ответы: заменяйте условие и формат данных на указанные в конкретной задаче.

### Задания 1, 3, 9, 17 и 18 — таблицы, графы и наборы данных

Для матрицы смежности, где отсутствие дороги обозначено нулём, степень каждой вершины — число ненулевых ячеек в строке:

```python
degrees = [sum(value != 0 for value in row) for row in matrix]
```

Это помогает сопоставлять таблицу с графом по структуре. После сопоставления длину дороги ищут в ячейке между соответствующими вершинами. Подробный пример: [разбор задания 1](../../Задания/01/разбор.md).

Для связанных таблиц можно индексировать записи по ключу, затем находить связанные записи:

```python
people_by_id = {row["id"]: row for row in people}
for relation in relations:
    child = people_by_id[relation["child_id"]]
    parent = people_by_id[relation["parent_id"]]
```

Для отбора строк таблицы используйте генераторное выражение:

```python
matching_rows = [row for row in rows if row[0] > 0 and row[1] != row[2]]
```

### Задания 2 и 15 — таблица истинности

Переберите все двоичные наборы аргументов с помощью `itertools.product()` и вычислите выражение:

```python
from itertools import product

for x, y, z in product((0, 1), repeat=3):
    result = (x and not y) or (y == z)
    print(x, y, z, int(result))
```

Запишите выражение в точности по условию, сохраняя скобки и отрицания.

### Задание 4 — декодирование префиксного кода

Если код удовлетворяет условию Фано, можно читать строку слева направо и выбирать совпавшее кодовое слово:

```python
codes = {"А": "0", "Б": "10", "В": "11"}
code_to_symbol = {code: symbol for symbol, code in codes.items()}

position = 0
decoded = []
while position < len(encoded):
    for code, symbol in code_to_symbol.items():
        if encoded.startswith(code, position):
            decoded.append(symbol)
            position += len(code)
            break
    else:
        raise ValueError("Последовательность не удалось декодировать")
```

Пример кодов здесь учебный. Метод однозначного чтения применим, когда кодовые слова не являются началами друг друга.

### Задания 5, 6 и 12 — моделирование алгоритма

Храните состояние исполнителя в переменных и изменяйте его строго по командам. Например, для движения по клеткам:

```python
x, y = 0, 0
for command in commands:
    if command == "вправо":
        x += 1
    elif command == "влево":
        x -= 1
```

Добавьте остальные команды и правила поворота из условия; проверяйте состояние после каждого шага, если важна траектория.

### Задания 7 и 11 — объём информации

Для непрерывной упаковки изображения в биты число байтов равно округлённому вверх объёму в битах:

```python
bits = width * height * bits_per_pixel
bytes_count = (bits + 7) // 8
```

Для звука объём без сжатия зависит от длительности, частоты дискретизации, разрядности и числа каналов:

```python
bits = seconds * samples_per_second * bits_per_sample * channels
```

Если символы кодируются равным минимальным числом бит, для алфавита из `alphabet_size` символов число бит на символ можно найти так:

```python
bits_per_symbol = (alphabet_size - 1).bit_length()
```

Сверяйте единицы измерения и условия округления с задачей.

### Задание 8 — перебор слов

```python
from itertools import product

count = 0
for letters in product("АБВ", repeat=5):
    word = "".join(letters)
    if word[0] != "Б" and "АА" not in word:
        count += 1
```

Поменяйте алфавит, длину и проверку на условия конкретной задачи. Для большого числа комбинаций оцените размер перебора заранее.

### Задание 10 — поиск в текстовом файле

```python
with open("text.txt", encoding="utf-8") as file:
    text = file.read()

count = text.lower().count("искомый фрагмент".lower())
```

`str.count()` считает неперекрывающиеся вхождения. Если условие различает регистр, требует границы слов или допускает перекрывающиеся совпадения, способ подсчёта нужно изменить.

### Задание 13 — проверка IP-адреса

```python
import ipaddress

network = ipaddress.ip_network("192.168.1.15/255.255.255.0", strict=False)
print(network.network_address)
print(network.num_addresses)
```

`num_addresses` включает все адреса сети; если нужны только адреса узлов, отдельно учтите правила условия и исключение специальных адресов.

### Задание 14 — перевод числа в систему счисления

```python
DIGITS = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"

def to_base(number, base):
    if number < 0 or not 2 <= base <= len(DIGITS):
        raise ValueError("Нужны number >= 0 и основание от 2 до 36")
    if number == 0:
        return "0"
    result = ""
    while number:
        number, remainder = divmod(number, base)
        result = DIGITS[remainder] + result
    return result
```

Функция рассчитана на неотрицательное число и основание от 2 до 36. Для обратного перевода числа с основанием до 36 подходит `int(number_text, base)`.

### Задания 16 и 23 — динамическое программирование

Если число способов попасть в состояние складывается из способов попасть в предыдущие состояния, сохраняйте уже вычисленные значения:

```python
ways = [0] * (last + 1)
ways[start] = 1

for value in range(start + 1, last + 1):
    ways[value] = sum(ways[previous] for previous in predecessors(value))
```

Правило `predecessors()` и обработку запрещённых состояний определяйте по условию. Для рекурсивных решений с повторными аргументами используйте кэширование из раздела `functools`.

### Задания 19–21 — позиции в игре

Кэшируйте результат для каждой позиции, чтобы не анализировать одинаковые состояния повторно:

```python
from functools import lru_cache

@lru_cache(None)
def winning(position):
    next_positions = tuple(moves(position))
    return any(not winning(next_position) for next_position in next_positions)
```

Здесь `moves(position)` должна возвращать все разрешённые ходы; для конечной позиции — пустую последовательность. Шаблон рассчитан на обычную конечную игру без циклов, в которой проигрывает игрок, которому некуда ходить. Для задач с формулировками «за один/два хода» отдельно учитывайте очередность игроков и требуемую глубину стратегии.

### Задание 22 — критический путь в графе зависимостей

Если задачи обрабатываются в топологическом порядке, раннее время завершения можно считать по зависимостям:

```python
finish = {}
for task in topological_order:
    finish[task] = duration[task] + max(
        (finish[parent] for parent in prerequisites[task]),
        default=0,
    )
```

В `prerequisites[task]` перечислите задачи, которые должны завершиться до `task`. Сам порядок должен соблюдать зависимости.

### Задание 24 — поиск серии символов

```python
best = current = 0
for char in text:
    if char in "0123456789":
        current += 1
        best = max(best, current)
    else:
        current = 0
```

Здесь считается самая длинная серия цифр; замените проверку символа на требование задачи.

### Задание 25 — перебор делителей

```python
from math import isqrt

divisors = []
for divisor in range(1, isqrt(number) + 1):
    if number % divisor == 0:
        divisors.append(divisor)
        if divisor * divisor != number:
            divisors.append(number // divisor)
```

Проверка до квадратного корня позволяет не перебирать все числа до `number`. При необходимости отсортируйте делители перед выводом.

### Задания 26 и 27 — оптимизация и большие файлы

Для выбора непересекающихся интервалов часто проверяют жадный порядок по времени окончания. Условие совместимости интервалов (`start >= last_end` или строгое сравнение) выбирайте по формулировке задачи:

```python
selected = []
last_end = None
for start, end in sorted(intervals, key=lambda item: item[1]):
    if last_end is None or start >= last_end:
        selected.append((start, end))
        last_end = end
```

Для больших файлов обрабатывайте записи по одной, не загружая всё содержимое в память:

```python
total = 0
count = 0
with open("data.txt", encoding="utf-8") as file:
    for line in file:
        value = int(line)
        total += value
        count += 1
```

Жадный выбор подходит не для каждой оптимизационной задачи. Сначала обоснуйте алгоритм и оцените, укладывается ли его сложность в ограничения.