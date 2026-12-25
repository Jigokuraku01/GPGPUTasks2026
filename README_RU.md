[English](README.md) · **Русский** · [← Галерея GPU](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Код](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) · CUDA · [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/602#issuecomment-6425839581)

# Устойчивая поразрядная сортировка

Моя реализация на CUDA сортирует **100 млн беззнаковых 32-битных ключей за 64,18 мс** на Tesla V100. За один проход ядра распределяют ключи по значению одного бита. Внутри каждой из двух групп сохраняется исходный порядок.

![Первый проход переносит чётные ключи 6, 4, 2, 0 перед нечётными 3, 1, 7, 5. Порядок внутри групп сохраняется.](docs/images/radix-ru.svg)

*Проследите за четвёркой и двойкой. У обеих в младшем бите стоит ноль, поэтому после первого прохода четвёрка по-прежнему идёт раньше двойки.*

## Как найти место для каждого ключа

1. **Подсчёт.** Для каждого блока из 256 ключей [первое ядро](src/kernels/cu/radix_sort_01_local_counting.cu) считает нули и единицы в выбранном разряде. В массив оно записывает сначала все счётчики нулей, затем все счётчики единиц.
2. **Смещения.** Два ядра [суммируют счётчики попарно](src/kernels/cu/radix_sort_02_global_prefixes_scan_sum_reduction.cu) и [вычисляют смещения](src/kernels/cu/radix_sort_03_global_prefixes_scan_accumulation.cu). Сумма всех предыдущих счётчиков даёт начальную позицию группы в выходном массиве.
3. **Перестановка.** [Последнее ядро](src/kernels/cu/radix_sort_04_scatter.cu) прибавляет к смещению номер ключа в своей группе внутри блока. Для этого поток собирает биты варпа в маску через `__ballot_sync`, считает предшествующие единицы через `__popc` и учитывает суммы предыдущих варпов.

[Цикл на CPU](src/main_radix_sort.cpp) запускает 32 прохода от младшего бита к старшему, чередуя два выходных буфера. Устойчивость каждого прохода сохраняет порядок, уже заданный младшими битами.

## Результат

По медиане десяти запусков скорость составила **1,56 млрд ключей в секунду**. Программа сверяет каждый ключ с результатом `std::sort`. Для сравнения, в [сортировке слиянием](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/README_RU.md) я определяю позицию каждого ключа двоичным поиском в соседней последовательности.

## Запуск

Для сборки нужны CMake 3.20 или новее, Ninja, компилятор C++17, GoogleTest, Vulkan SDK с `glslc` и CUDA Toolkit. [Скрипты для Linux](scripts/linux/) помогут установить зависимости. В параметре `CMAKE_CUDA_ARCHITECTURES` замените `86` на версию Compute Capability вашей видеокарты без точки.

```sh
git clone --single-branch --branch task05 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_radix_sort
./build/main_radix_sort 0
```

Последний аргумент выбирает устройство CUDA. Замените `0` на индекс своей видеокарты.

---

[← Префиксные суммы](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/README_RU.md) · [Все проекты](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Сортировка слиянием →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/README_RU.md)

[Исходное задание ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task05)
