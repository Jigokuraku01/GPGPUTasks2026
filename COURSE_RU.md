# Вычисления и графика на GPU

**Андрей Кашенин** · [English gallery](README.md) · [Параллельные алгоритмы](#параллельные-алгоритмы)

Здесь собраны мои проекты на CUDA, OpenCL и GLSL. Нажми на картинку, чтобы открыть ветку с кодом, разбором алгоритма и инструкцией по запуску. Страницы проектов написаны на английском.

## Графика

[![Двор в Сан-Мигеле, где цвет обозначает нормаль к поверхности](docs/images/san-miguel.webp)](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10)

[**Растеризация на CUDA**](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) · San Miguel · 9,98 млн треугольников за 9,07 мс · NVIDIA Tesla V100

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08"><img src="docs/images/ambient_occlusion.webp" alt="Модель гнома с мягкими тенями под бородой"><br><strong>Трассировка лучей</strong></a><br>
      <sub>Построение BVH на GPU и затенение</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09"><img src="docs/images/sdf.webp" alt="Зелёный одноглазый персонаж машет рукой и моргает"><br><strong>Персонаж на GLSL</strong></a><br>
      <sub>Вся сцена в одном шейдере</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02"><img src="docs/images/mandelbrot.webp" alt="Золотые спирали на границе множества Мандельброта"><br><strong>Множество Мандельброта</strong></a><br>
      <sub>Один поток OpenCL на пиксель</sub>
    </td>
  </tr>
</table>

## Параллельные алгоритмы

Обе сортировки работают со 100 млн ключей. Первая группирует их по одному биту, вторая ищет позицию каждого ключа в соседней отсортированной последовательности.

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05"><img src="docs/images/radix.svg" alt="Разделение на чётные и нечётные ключи"><br><strong>Поразрядная сортировка</strong></a><br>
      <sub>Стабильная перестановка по одному биту</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06"><img src="docs/images/merge.svg" alt="Слияние двух отсортированных последовательностей"><br><strong>Сортировка слиянием</strong></a><br>
      <sub>Двоичный поиск позиции для каждого ключа</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04"><img src="docs/images/prefix-scan.svg" alt="Перенос суммы из первого тайла во второй"><br><strong>Префиксные суммы</strong></a><br>
      <sub>100 млн частичных сумм за 1,001 мс</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07"><img src="docs/images/sparse.svg" alt="Скорость обработки строк разной длины"><br><strong>Разреженные матрицы</strong></a><br>
      <sub>Один варп на строку, пять распределений</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03"><img src="docs/images/tensor-cores.svg" alt="Строка и столбец определяют элемент произведения матриц"><br><strong>Умножение на Tensor Cores</strong></a><br>
      <sub>61,37 TFLOP/s с накоплением в FP32</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01"><img src="docs/images/coalescing.svg" alt="Разрозненные и последовательные обращения к памяти"><br><strong>Доступ к памяти</strong></a><br>
      <sub>Сложение матриц за 1,95 мс вместо 96,70</sub>
    </td>
  </tr>
</table>

### [Устройства OpenCL](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00)

Процессор и видеокарта на моём ноутбуке поддерживают разные версии OpenCL C. Я написал утилиту на C++, которая находит устройства, показывает размер строки кэша и доступные возможности каждого из них.

<p align="center">
  <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00"><img width="680" src="docs/images/devices.svg" alt="Две платформы со строками кэша 64 и 128 байт"></a>
</p>

## Результаты

Для сравнения использованы замеры на NVIDIA Tesla V100. На страницах проектов я отдельно отметил локальные запуски на RTX 3050 Laptop GPU.

<details>
<summary>Все 11 веток и отчёты замеров</summary>

| Ветка | Проект | Результаты или платформа |
| :--- | :--- | :--- |
| [task10](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) | [Растеризация на CUDA](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011) |
| [task08](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [Трассировка лучей](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/808#issuecomment-7085823559) |
| [task09](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) | [Персонаж на GLSL](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) | GLSL · Shadertoy |
| [task02](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) | [Множество Мандельброта](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/310#issuecomment-6000969869) |
| [task03](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) | [Умножение на Tensor Cores](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099) |
| [task01](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) | [Доступ к памяти](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/211#issuecomment-5859472249) |
| [task04](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) | [Префиксные суммы](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/496#issuecomment-6273781513) |
| [task05](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) | [Поразрядная сортировка](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/602#issuecomment-6425839581) |
| [task06](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06) | [Сортировка слиянием](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/672#issuecomment-6581913919) |
| [task07](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07) | [Разреженные матрицы](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07) | [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/729#issuecomment-6748276769) |
| [task00](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) | [Устройства OpenCL](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) | C++ · OpenCL |

</details>

Мои решения основаны на [материалах курса CS Space](https://github.com/GPGPUCourse/GPGPUTasks2026) и используют его тесты и сцены. [Исходная страница курса](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/bca4d90808ef9100d82e0f758bf7171ce429f372/README.md) · [Слайды](slides/) · [Записи лекций](https://www.youtube.com/watch?v=H0NVZ8k3wno&list=PLBD2NlYIwZ2d9Vii8OEKOJqdm74zOXZEY)
