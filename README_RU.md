[English](README.md) · **Русский** · [← Галерея GPU](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Код](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) · OpenCL

# Устройства OpenCL на одном ноутбуке

Почему OpenCL от Intel видит процессор AMD? Чтобы разобраться, какие устройства доступны на моём ноутбуке и какие ядра на них можно запустить, я написал консольную утилиту на C++. Она показывает, сколько памяти доступно каждому устройству, с какой версией OpenCL C оно работает и какие операции поддерживает.

![На процессоре Ryzen платформа Intel OpenCL сообщает о строке кэша в 64 байта, на видеокарте RTX 3050 платформа NVIDIA CUDA — в 128 байт.](docs/images/devices-ru.svg)

## Две платформы, два устройства

Название платформы указывает, чью реализацию OpenCL использует программа. Название устройства показывает, какой процессор выполнит вычисления. На моём ноутбуке реализация Intel работает с AMD Ryzen, а реализация NVIDIA — с GeForce RTX 3050.

| Что показала утилита `enumDevices` | Ryzen 7 6800HS | GeForce RTX 3050 Laptop |
| :--- | ---: | ---: |
| Тип устройства | CPU | GPU |
| Глобальная память | 14 724 МиБ | 3 790 МиБ |
| Размер строки кэша | 64 байта | 128 байт |
| Версия OpenCL C | 3.1 | 1.2 |
| Доступен компилятор | Да | Да |

## Как получить свойства устройства

В [`main.cpp`](src/main.cpp) я перебираю все устройства каждой платформы. Для каждого свойства дважды вызываю `clGetDeviceInfo`. Сначала узнаю размер ответа в байтах и выделяю буфер нужной длины. Затем получаю само значение. Так можно прочитать и одно число, и длинный список расширений.

Для вычислений двойной точности полезно знать, какие именно операции поддерживает устройство. Я разбираю битовую маску `CL_DEVICE_DOUBLE_FP_CONFIG` и вывожу доступные режимы округления, поддержку денормализованных чисел и совмещённого умножения со сложением (FMA).

## Запуск

Понадобятся компилятор с поддержкой C++17, CMake, Ninja и установленная среда выполнения OpenCL. Заголовочные файлы и загрузчик OpenCL уже есть в репозитории.

```sh
git clone --single-branch --branch task00 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2 --target enumDevices
./build/enumDevices
```

---

[Все проекты](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Сложение матриц →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task01/README_RU.md)

[Исходное задание ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task00)
