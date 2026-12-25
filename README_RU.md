[English](README.md) · **Русский** · [← Галерея GPU](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Код](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) · CUDA · [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/496#issuecomment-6273781513)

# Префиксные суммы за один проход

Для каждого элемента массива я вычисляю сумму от начала массива до этого элемента включительно. На Tesla V100 моё ядро CUDA обрабатывает **100 млн беззнаковых целых чисел за 1,001 мс**. Блоки обмениваются промежуточными суммами в рамках одного запуска ядра.

![Сумма первых четырёх чисел равна 10. Во второй части к локальным суммам 5, 6, 8 и 11 прибавляется 10. Получаются 15, 16, 18 и 21.](docs/images/prefix-scan-ru.svg)

*Первые четыре числа в сумме дают 10. Поэтому для второго фрагмента локальные суммы 5, 6, 8 и 11 превращаются в 15, 16, 18 и 21. В ядре один фрагмент содержит 4 096 элементов.*

## Как учесть сумму предыдущих фрагментов

1. **Локальный подсчёт.** Блок из 256 потоков берёт очередной фрагмент. Каждый поток читает по четыре соседних числа через `uint4` и считает их префиксные суммы. Потоки внутри варпа [обмениваются частичными суммами](src/kernels/cu/prefix_sum_01_reduction.cu#L25-L39) через регистры.
2. **Сумма фрагмента.** Первый варп считает префиксные суммы по сегментам фрагмента. Один поток атомарно записывает сумму фрагмента и флаг готовности в одно 64-битное слово.
3. **Поиск готового префикса.** Варп [просматривает предыдущие фрагменты](src/kernels/cu/prefix_sum_01_reduction.cu#L41-L87) группами по 32 и складывает их суммы. Как только он встречает готовый префикс, остаётся прибавить его и остановиться. Все более ранние фрагменты уже учтены.
4. **Запись результата.** Блок публикует полный префикс для следующих блоков, прибавляет найденную сумму к локальным результатам и [записывает их в выходной массив](src/kernels/cu/prefix_sum_01_reduction.cu#L139-L189).

## Проверка результата

[Тестовая программа](src/main_prefix_sum.cpp) последовательно вычисляет префиксные суммы на CPU и сравнивает с эталоном все 100 млн результатов GPU. По медиане десяти запусков скорость составила **99,86 млрд элементов в секунду**.

## Запуск

Для сборки нужны CMake 3.20 или новее, Ninja, компилятор C++17, GoogleTest, Vulkan SDK с `glslc` и CUDA Toolkit. [Скрипты для Linux](scripts/linux/) помогут установить зависимости. В параметре `CMAKE_CUDA_ARCHITECTURES` замените `86` на версию Compute Capability вашей видеокарты без точки.

```sh
git clone --single-branch --branch task04 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_prefix_sum
./build/main_prefix_sum 0
```

Последний аргумент выбирает устройство CUDA. Замените `0` на индекс своей видеокарты.

---

[← Tensor Cores](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/README_RU.md) · [Все проекты](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Поразрядная сортировка →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task05/README_RU.md)

[Исходное задание ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task04)
