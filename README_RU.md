[English](README.md) · **Русский** · [← Галерея GPU](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Код](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) · OpenCL · [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/310#issuecomment-6000969869)

# Множество Мандельброта и параллельное суммирование

При отрисовке фрактала каждый пиксель можно вычислить независимо. При суммировании массива миллионы результатов нужно свести к одному числу. Я реализовал обе задачи на OpenCL. На изображении ниже — фрагмент множества Мандельброта размером **2 048 × 2 048 пикселей**.

<p align="center">
  <a href="docs/images/mandelbrot.webp"><img src="docs/images/mandelbrot.webp" width="620" alt="Тонкие золотистые ветви закручиваются в спираль на тёмно-синем фоне вдоль границы множества Мандельброта"></a>
</p>

*Кадр получен на RTX 3050 Laptop GPU. Откройте изображение в полном размере, чтобы рассмотреть самые мелкие спирали.*

## Один поток на пиксель

[Ядро OpenCL](src/kernels/cl/mandelbrot.cl) сопоставляет центру пикселя комплексное число `c`. Начиная с `z = c`, поток повторяет вычисление `z ← z² + c`. Для одних точек модуль `z` превышает порог за несколько шагов. Вблизи границы множества могут понадобиться все 256 итераций. [Программа на CPU](src/main_mandelbrot.cpp) переводит полученные значения в цвета.

На Tesla V100 медианное время вычисления за десять запусков составило **0,928 мс**. Я сравнил нормированные значения для каждого пикселя с расчётом на CPU. Средняя абсолютная разница составила **0,942 %**.

## Как сложить 100 миллионов чисел

Если каждый поток атомарно прибавляет свой элемент к общей сумме, все потоки конкурируют за один адрес. В двух моих реализациях группы по 256 потоков сначала складывают числа в локальной памяти. В глобальную память каждая группа передаёт только свою сумму.

| Вариант | Запись в глобальную память | Медиана на V100 |
| :--- | :--- | ---: |
| [Базовый](src/kernels/cl/sum_01_atomics.cl) | Атомарное сложение для каждого числа | 2,270 мс |
| [Пакетная загрузка](src/kernels/cl/sum_02_atomics_load_k.cl) | Одно атомарное сложение на пакет | 1,188 мс |
| [Редукция внутри группы](src/kernels/cl/sum_03_local_memory_atomic_per_workgroup.cl) | Одно атомарное сложение на группу | **0,512 мс** |
| [Редукция за два прохода](src/kernels/cl/sum_04_local_reduction.cl) | Запись частичных сумм для второго прохода | **0,514 мс** |

В [двухпроходной версии](src/main_sum.cpp) первый запуск ядра сводит 100 млн беззнаковых целых чисел к 4 096 частичным суммам, а второй — к одному числу. При таком размере массива отказ от последних атомарных операций почти не повлиял на время выполнения.

## Запуск

Понадобятся CMake 3.20 или новее, Ninja, компилятор с поддержкой C++17, GoogleTest, Vulkan SDK с `glslc` и среда выполнения OpenCL. [Зависимости для Linux](scripts/linux/).

```sh
git clone --single-branch --branch task02 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DGPU_CUDA_SUPPORT=OFF
cmake --build build --parallel 2 --target main_mandelbrot main_sum
./build/main_mandelbrot 0
./build/main_sum 0
```

Замените `0` в обеих командах запуска на индекс нужного устройства OpenCL. Изображение фрактала появится в файле `mandelbrot GPU.bmp` в текущем каталоге.

---

[← Сложение матриц](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task01/README_RU.md) · [Все проекты](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Tensor Cores →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/README_RU.md)

[Исходное задание ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task02)
