# Вычисления и графика на GPU

[English](README.md) · **Русский** · [Графика](#графика) · [Параллельные алгоритмы](#параллельные-алгоритмы) · [Замеры](#результаты)

**Андрей Кашенин** · 11 проектов на C++, CUDA, OpenCL и GLSL

На GPU я отрисовывал сцены из миллионов треугольников, сортировал 100 млн ключей и умножал матрицы на Tensor Cores. Нажмите на изображение, чтобы открыть разбор алгоритма, код и инструкцию по запуску.

## Графика

[![Двор San Miguel. Цвет каждой поверхности показывает направление нормали](docs/images/san-miguel.webp)](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README_RU.md)

[**Растеризация на CUDA**](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README_RU.md) · San Miguel · 9,98 млн треугольников · NVIDIA Tesla V100

Мне удалось сократить медианное время кадра с **75,03 до 9,07 мс**. На маленькой модели Gnome первая версия оказалась быстрее. [Сравнить все три сцены →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README_RU.md#когда-оптимизация-окупается)

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/README_RU.md"><img src="docs/images/ambient_occlusion.webp" alt="Модель гнома с мягкими тенями под бородой"><br><strong>Трассировка лучей</strong></a><br>
      <sub>Построение LBVH и расчёт затенения на GPU</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/README_RU.md"><img src="docs/images/sdf.webp" alt="Зелёный одноглазый персонаж машет рукой и моргает"><br><strong>Персонаж на GLSL</strong></a><br>
      <sub>Вся сцена в одном шейдере</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/README_RU.md"><img src="docs/images/mandelbrot.webp" alt="Золотые спирали на границе множества Мандельброта"><br><strong>Множество Мандельброта</strong></a><br>
      <sub>Один поток OpenCL на пиксель</sub>
    </td>
  </tr>
</table>

## Параллельные алгоритмы

Обе сортировки работают со 100 млн ключей. Первая группирует их по одному биту, вторая ищет позицию каждого ключа в соседней отсортированной последовательности.

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task05/README_RU.md"><img src="docs/images/radix-ru.svg" alt="Разделение на чётные и нечётные ключи"><br><strong>Поразрядная сортировка</strong></a><br>
      <sub>Стабильная перестановка по одному биту</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/README_RU.md"><img src="docs/images/merge-ru.svg" alt="Слияние двух отсортированных последовательностей"><br><strong>Сортировка слиянием</strong></a><br>
      <sub>Двоичный поиск позиции для каждого ключа</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/README_RU.md"><img src="docs/images/prefix-scan-ru.svg" alt="Перенос суммы из первого тайла во второй"><br><strong>Префиксные суммы</strong></a><br>
      <sub>100 млн частичных сумм за 1,001 мс</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task07/README_RU.md"><img src="docs/images/sparse-ru.svg" alt="Скорость обработки строк разной длины"><br><strong>Разреженные матрицы</strong></a><br>
      <sub>Один варп на строку, пять распределений</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/README_RU.md"><img src="docs/images/tensor-cores-ru.svg" alt="Строка и столбец определяют элемент произведения матриц"><br><strong>Умножение на Tensor Cores</strong></a><br>
      <sub>61,37 TFLOP/s с накоплением в FP32</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task01/README_RU.md"><img src="docs/images/coalescing-ru.svg" alt="Разрозненные и последовательные обращения к памяти"><br><strong>Доступ к памяти</strong></a><br>
      <sub>Сложение матриц · 96,70 → 1,95 мс</sub>
    </td>
  </tr>
</table>

### [Устройства OpenCL](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/README_RU.md)

Процессор и видеокарта на моём ноутбуке поддерживают разные версии OpenCL C. Я написал утилиту на C++, которая находит устройства, показывает размер строки кэша и доступные возможности каждого из них.

<p align="center">
  <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/README_RU.md"><img width="680" src="docs/images/devices-ru.svg" alt="Две платформы со строками кэша 64 и 128 байт"></a>
</p>

## Результаты

Время выполнения я измерял на **NVIDIA Tesla V100** в системе тестирования CS Space. Локальные запуски на RTX 3050 Laptop GPU отмечены отдельно. В таблице название проекта ведёт к описанию на русском, а ветка — к исходникам.

<details>
<summary>Все 11 веток и отчёты замеров</summary>

| Ветка | Проект | Результаты или платформа |
| :--- | :--- | :--- |
| [task10](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) | [Растеризация на CUDA](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README_RU.md) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011) |
| [task08](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [Трассировка лучей](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/README_RU.md) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/808#issuecomment-7085823559) |
| [task09](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) | [Персонаж на GLSL](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/README_RU.md) | GLSL · Shadertoy |
| [task02](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) | [Множество Мандельброта](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/README_RU.md) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/310#issuecomment-6000969869) |
| [task03](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) | [Умножение на Tensor Cores](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/README_RU.md) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099) |
| [task01](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) | [Доступ к памяти](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task01/README_RU.md) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/211#issuecomment-5859472249) |
| [task04](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) | [Префиксные суммы](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/README_RU.md) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/496#issuecomment-6273781513) |
| [task05](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) | [Поразрядная сортировка](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task05/README_RU.md) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/602#issuecomment-6425839581) |
| [task06](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06) | [Сортировка слиянием](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/README_RU.md) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/672#issuecomment-6581913919) |
| [task07](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07) | [Разреженные матрицы](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task07/README_RU.md) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/729#issuecomment-6748276769) |
| [task00](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) | [Устройства OpenCL](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/README_RU.md) | C++ · OpenCL |

</details>

Мои решения основаны на [материалах курса CS Space](https://github.com/GPGPUCourse/GPGPUTasks2026) и используют его тесты и сцены. [Исходная страница курса](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/bca4d90808ef9100d82e0f758bf7171ce429f372/README.md) · [Слайды](slides/) · [Записи лекций](https://www.youtube.com/watch?v=H0NVZ8k3wno&list=PLBD2NlYIwZ2d9Vii8OEKOJqdm74zOXZEY)
