# Вычисления на видеокартах

**Андрей Кашенин** · [CS Space, осень 2026](https://csspace.io/course/2026fall-gpu) · [English overview](README.md)

В первом столбце открываются мои ветки с решениями, во втором — условия заданий в репозитории курса. Замеры сделаны на Tesla V100. В [английской сводке](README.md#solutions) для каждого задания есть ссылки на код и отчёт проверки или PR.

| [Мандельброт · OpenCL](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) | [Трассировка лучей · CUDA](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [Анимация · GLSL](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) |
| :---: | :---: | :---: |
| ![Фрактал Мандельброта](docs/images/mandelbrot.webp) | ![Затенение модели гнома](docs/images/ambient_occlusion.webp) | ![Одноглазый персонаж машет рукой и моргает](docs/images/sdf.webp) |

## Задания

| Решение | Условие | Что получилось | Срок | Баллы |
| :--- | :--- | :--- | :--- | ---: |
| [task00](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) | [Устройства OpenCL](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task00) | Перечисление платформ, проверка типа устройства и объёма памяти. | 21.09 | 5 |
| [task01](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) | [Сложение матриц](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task01) | Согласованный доступ к памяти. На матрице 16 384 × 8 192 время сократилось с 96,703 до 1,947 мс. | 28.09 | 5 |
| [task02](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) | [Множество Мандельброта и редукция](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task02) | Теория и практика. Кадр 2 048 × 2 048 за 0,928 мс. Суммирование чисел с локальной памятью и атомарными операциями. | 05.10 | 4 + 6 |
| [task03](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) | [Транспонирование и умножение матриц](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task03) | Умножение на Tensor Cores с накоплением в FP32. Итоговый вариант показал 61,37 TFLOP/s. | 12.10 | 10 |
| [task04](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) | [Префиксные суммы](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task04) | Включительная префиксная сумма для 100 млн целых чисел за 1,001 мс. | 19.10 | 10 |
| [task05](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) | [Поразрядная сортировка](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task05) | Radix sort. 100 млн ключей за 64,18 мс. | 26.10 | 10 |
| [task06](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06) | [Сортировка слиянием](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task06) | Merge sort. 100 млн ключей за 76,29 мс. | 02.11 | 10 |
| [task07](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07) | [Разреженные матрицы](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task07) | Умножение CSR-матрицы на вектор. Один варп обрабатывает одну строку. | 09.11 | 5 |
| [task08](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [Трассировка лучей](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task08) | Обход BVH и построение LBVH на GPU. Для 12,76 млн треугольников построение заняло 13,72 мс. | 16.11 и 23.11 | 5 + 10 |
| [task09](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) | [Знаковые поля расстояний](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task09) | Процедурный персонаж в GLSL. Взмах руки, моргание, освещение и тени. | 30.11 | 7 |
| [task10](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) | [Программная растеризация](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task10) | Растеризация в CUDA по мотивам [CudaRaster](https://research.nvidia.com/sites/default/files/pubs/2011-08_High-Performance-Software-Rasterization/laine2011hpg_paper.pdf). Среднее время кадра на трёх сценах сократилось с 50,93 до 9,13 мс. | 07.12 | 10 |

Сроки и баллы взяты из [исходного расписания курса](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/bca4d90808ef9100d82e0f758bf7171ce429f372/README.md). Там же перечислены дополнительные задания и условия начисления баллов престижа.

## Растеризация на CUDA

[![Двор с фонтаном в сцене San Miguel. Цветом показаны нормали к поверхности.](docs/images/san-miguel.webp)](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10)

На сцене San Miguel почти 10 млн треугольников. Я разделил экран на тайлы 16 × 16 пикселей. В плотных тайлах каждый варп проверяет маску покрытия и пропускает треугольники, которые не задевают его область 8 × 4. Время кадра на этой сцене сократилось с **75,03 до 9,07 мс**. На маленькой модели гнома первая версия оказалась быстрее.

[Сравнение трёх сцен](README.md#cuda-rasterization) · [Запуск трассировки лучей](README.md#run-the-ray-tracer) · [Умножение матриц](README.md#tensor-core-matrix-multiplication)

## Материалы курса

- [Аннотация курса](https://csspace.io/course/2026fall-gpu)
- [Записи лекций](https://www.youtube.com/watch?v=H0NVZ8k3wno&list=PLBD2NlYIwZ2d9Vii8OEKOJqdm74zOXZEY)
- [Таблица лучших решений](https://github.com/GPGPUCourse/GPGPUTasks2026/blob/main/LEADERBOARD.md)
- [Слайды](slides/)
- [Билеты к экзамену](%D0%AD%D0%BA%D0%B7%D0%B0%D0%BC%D0%B5%D0%BD%20%D0%BF%D0%BE%20GPGPU%202026%2C%20CS%20Space.pdf)

<p align="center">
  <img width="400" src="gpgpu_streaming_multiprocessor.jpg" alt="Схема потокового мультипроцессора">
</p>
