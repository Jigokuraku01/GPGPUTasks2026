[English](README.md) · **Русский** · [← Галерея GPU](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Код](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) · OpenCL · [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/211#issuecomment-5859472249)

# Сложение матриц и доступ к памяти в OpenCL

Два ядра вычисляют `C[i] = A[i] + B[i]` для **134 217 728 элементов**. На Tesla V100 я сократил медианное время с **96,703 до 1,947 мс**, распределив соседние элементы матрицы между соседними потоками.

![В первом ядре шесть соседних потоков обращаются к разбросанным по памяти элементам, во втором — к шести идущим подряд. Время работы составило 96,703 и 1,947 мс соответственно.](docs/images/coalescing-ru.svg)

*Цветом показаны первые шесть обращений к памяти. Расстояния на схеме условные, точный шаг можно увидеть по индексам.*

## Что читают два соседних потока

В [первом ядре](src/kernels/cl/aplusb_matrix_bad.cl) поток с линейным номером `t` обращается к элементу `(t × 65 537) mod N`. Поток 0 читает элемент 0, а поток 1 — элемент 65 537. В каждом из массивов между этими адресами **262 148 байт**. Шаг нечётный, а `N = 2²⁷`, поэтому каждый элемент встречается ровно один раз.

Во [втором ядре](src/kernels/cl/aplusb_matrix_good.cl) индекс равен `y × width + x`. В пределах строки адреса соседних элементов отличаются всего на **4 байта**. Видеокарта может объединить запросы соседних потоков и выполнить меньше транзакций памяти.

## Сравнение на Tesla V100

| Доступ к памяти | Размер рабочей группы | Медиана 10 запусков |
| :--- | ---: | ---: |
| С большим шагом | 256 × 1 | 96,703 мс |
| По строкам | 128 × 2 | **1,947 мс** |

В [тесте](src/main_aplusb_matrix.cpp) две входные матрицы и одна выходная. Размер каждой — 16 384 × 8 192 элемента типа `uint`. Программа проверяет каждую сумму на CPU. На этих данных вторая реализация быстрее первой в **49,7 раза**.

## Запуск

Понадобятся CMake 3.20 или новее, Ninja, компилятор с поддержкой C++17, GoogleTest, Vulkan SDK с `glslc` и среда выполнения OpenCL. [Зависимости для Linux](scripts/linux/).

```sh
git clone --single-branch --branch task01 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DGPU_CUDA_SUPPORT=OFF
cmake --build build --parallel 2 --target main_aplusb_matrix
./build/main_aplusb_matrix 0
```

Последний аргумент задаёт номер устройства OpenCL. Замените `0` на индекс нужного устройства.

---

[← Устройства OpenCL](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/README_RU.md) · [Все проекты](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Множество Мандельброта →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/README_RU.md)

[Исходное задание ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task01)
