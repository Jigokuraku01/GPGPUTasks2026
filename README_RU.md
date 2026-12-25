[English](README.md) · **Русский** · [← Галерея GPU](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Код](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) · CUDA · [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099)

# Умножение матриц на Tensor Cores

На Tesla V100 моя реализация на CUDA перемножила матрицы размером **2 048 × 1 024** и **1 024 × 4 096** за **0,280 мс**. В это время входит упаковка входных данных для Tensor Cores.

![Выделенные строка матрицы A и столбец матрицы B дают один элемент произведения. Сумма накапливается в FP32.](docs/images/tensor-cores-ru.svg)

## Как использовать загруженные данные несколько раз

На один элемент результата приходится 1 024 умножения со сложением. Если вычислять прямоугольный фрагмент матрицы целиком, соседние потоки могут использовать одни и те же строки A и столбцы B.

| Реализация | Входные данные / накопление | Медианное время |
| :--- | :--- | ---: |
| [Прямое умножение](src/kernels/cu/matrix_03_multiply_naive.cu) | FP32 / FP32 | 9,512 мс |
| [Блоки в разделяемой памяти](src/kernels/cu/matrix_04_multiply_via_local_memory.cu) | FP32 / FP32 | 1,748 мс |
| [Tensor Cores](src/kernels/cu/matrix_05_multiply_wmma.cu) | FP16 / FP32 | **0,280 мс** |

В блочном ядре FP32 каждый поток накапливает 8 × 4 элемента результата. Для Tensor Cores я упаковываю входные значения в FP16. На архитектуре Volta ядро использует инструкции `mma.sync` и может разбить фрагмент 128 × 128 на четыре части по 64 × 64. Так ближе к концу вычислений больше блоков могут работать параллельно.

## Скорость и точность

[Текущая версия](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099) показала **61,37 TFLOP/s**, а [более ранняя экспериментальная версия](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6127620133) — **64,28 TFLOP/s**. Обе оценки основаны на медиане десяти запусков.

Для текущей версии с входными данными в FP16 я [сравнил результат с расчётом на CPU](src/main_02_matrix_multiply.cpp). Медиана относительной ошибки составила 0,000265, а 99-й процентиль — 0,0169.

## Транспонирование матрицы объёмом 512 МиБ

[Ядро транспонирования](src/kernels/cu/matrix_02_transpose_coalesced_via_local_memory.cu) загружает в разделяемую память фрагмент 64 × 64. Я добавил в конец каждой строки место под один `float`, чтобы при чтении столбца потоки одного варпа обращались к разным банкам памяти. В глобальной памяти соседние потоки читают и записывают данные по соседним адресам.

В [тесте на матрице 8 192 × 16 384](src/main_01_matrix_transpose.cpp) первая версия затратила 189,39 мс, а оптимизированная — **1,43 мс**.

## Запуск

Понадобятся CMake 3.20 или новее, Ninja, компилятор с поддержкой C++17, GoogleTest, Vulkan SDK с `glslc` и CUDA Toolkit. Замените `86` в параметрах сборки на значение Compute Capability вашей видеокарты без точки. [Зависимости для Linux](scripts/linux/).

```sh
git clone --single-branch --branch task03 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_matrix_transpose main_matrix_multiply
./build/main_matrix_transpose 0
./build/main_matrix_multiply 0
```

Замените `0` в обеих командах запуска на индекс нужного устройства CUDA. Для оптимизаций под Volta нужна сборка под SM 70 и версия CUDA Toolkit с поддержкой этой архитектуры. Пример выше рассчитан на SM 86 и использует WMMA.

---

[← Множество Мандельброта](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/README_RU.md) · [Все проекты](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Префиксные суммы →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/README_RU.md)

[Исходное задание ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task03)
