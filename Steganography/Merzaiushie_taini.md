<img width="1113" height="379" alt="2026-10-06_07-38-56" src="https://github.com/user-attachments/assets/a175fe2f-b418-4f13-aaa5-18dbba2794f5" />

1.Проверим тип файла:
```
file task.gif
```
Получаем:
```
GIF image data, version 89a, 120 x 120
```

2.Проверим количество кадров с помощью Python:
```python
from PIL import Image

im = Image.open("task.gif")

print("size:", im.size)
print("frames:", im.n_frames)
print("duration:", im.info.get("duration"))
```
Результат:
```
size: (120, 120)
frames: 257
duration: 80
```
размер каждого кадра — 120 × 120

257 кадров

каждый кадр показывается 80 мс.

3.Смотрим на разницу между кадрами:
```python
from PIL import Image
import numpy as np

im = Image.open("task.gif")

frames = []

for i in range(im.n_frames):
    im.seek(i)
    frame = np.array(im.convert("L"), dtype=np.int16)
    frames.append(frame)

frames = np.stack(frames)

diff = frames[1:] - frames[:-1]

print(diff.shape)
print(diff.min(), diff.max())
```
Получаем:
```
(256, 120, 120)
-1 2
```

Между 257 кадрами существует ровно:
```
257 - 1 = 256
```
переходов.

А при анализе разностей встречаются значения:
```
-1, 0, +1, +2
```
Причём +2 встречается всего 128 раз

То есть +2 выглядит как искусственно добавленный сигнал

4.Ищем координаты скрытого сигнала

Размер кадра:
```
120 × 120 = 14400 пикселей
```
Удобно временно представить изображение как одномерный массив:
```
index = y * 120 + x
```
проверяем:
```
pixel = t + offset
```
где t принимает значения от 0 до 255.

Для каждого возможного offset проверяем, насколько хорошо выбранные пиксели подходят под идею скрытого сигнала.

Нас особенно интересует offset, при котором для всех 256 переходов изменение положительное:
```
+1 или +2
```
Код:
```python
for offset in range(14400 - 256):
    values = []

    for t in range(256):
        index = offset + t
        y, x = divmod(index, 120)

        values.append(diff[t, y, x])

    values = np.array(values)

    if np.all((values == 1) | (values == 2)):
        print("possible offset:", offset)
```
Получаем:
```
possible offset: 10
```

Мы знаем, что строка должна начинаться с:
```
CODEBY{
```
В ASCII:
```
C = 0x43 = 01000011
O = 0x4f = 01001111
D = 0x44 = 01000100
E = 0x45 = 01000101
B = 0x42 = 01000010
Y = 0x59 = 01011001
{ = 0x7b = 01111011
```
Если попробовать интерпретировать:
```
+1 → 1
+2 → 0
```
получается начало:
```
01000011 01001111 01000100 01000101 ...
```
то есть:
```
CODE...
```
Это окончательно подтверждает правильность метода.

Следовательно:
```
+1 = 1
+2 = 0
```

5.Автоматически извлекаем байты. Весь solve можно объединить в один скрипт:
```python
from PIL import Image
import numpy as np

GIF = "task.gif"

# Load all frames
im = Image.open(GIF)

frames = []

for i in range(im.n_frames):
    im.seek(i)
    frames.append(
        np.array(im.convert("L"), dtype=np.int16)
    )

frames = np.stack(frames)

# Difference between consecutive frames
diff = frames[1:] - frames[:-1]

# Find a sequence of 256 pixels which always changes by +1 or +2
offset = None

for off in range(120 * 120 - 256):
    values = []

    for t in range(256):
        index = off + t
        y, x = divmod(index, 120)

        values.append(diff[t, y, x])

    values = np.array(values)

    if np.all((values == 1) | (values == 2)):
        offset = off
        break

print("offset =", offset)

# Extract bits
bits = []

for t in range(256):
    index = offset + t
    y, x = divmod(index, 120)

    delta = diff[t, y, x]

    # +1 -> 1
    # +2 -> 0
    bits.append("1" if delta == 1 else "0")

# Convert bits to bytes
data = bytes(
    int("".join(bits[i:i+8]), 2)
    for i in range(0, len(bits), 8)
)

print(data)
print(data.rstrip(b"\x00").decode())
```
Вывод:
```
offset = 10
b'CODEBY{d3lt4_fr4m3s_4r3_s3cr3t}\x00'
CODEBY{d3lt4_fr4m3s_4r3_s3cr3t}
```
