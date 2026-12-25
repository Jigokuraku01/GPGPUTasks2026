[English](README.md) · **Русский** · [← Галерея GPU](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Код](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) · CUDA · [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/808#issuecomment-7085823559)

# Трассировка лучей на CUDA

Слева цвет показывает, в какой треугольник попал луч из камеры. Справа видно, какая часть окружающего пространства открыта из точки попадания. Обратите внимание на область под бородой гнома и складки сумки. Там соседние поверхности перекрывают больше всего света.

| Ближайшее пересечение · номера треугольников | Затенение · ambient occlusion |
| :---: | :---: |
| ![Треугольники модели гнома выделены разными цветами](docs/images/face_ids.webp) | ![Мягкие тени под бородой и в складках сумки](docs/images/ambient_occlusion.webp) |

*Gnome · 764 треугольника · 2 177 × 1 901 пиксель · восемь дополнительных лучей на каждую видимую точку поверхности.*

## Как пропустить тысячи треугольников за одну проверку

Я построил на GPU линейную иерархию ограничивающих объёмов (LBVH). Если луч проходит мимо границ узла, можно пропустить все треугольники в его поддереве.

1. **Упорядочиваю треугольники.** Для центра каждого треугольника беру по десять бит от каждой нормализованной координаты. Чередую биты трёх осей и получаю 30-битный [код Мортона](src/kernels/cu/morton_codes.cu). Устойчивая сортировка из Thrust расставляет индексы треугольников по этим кодам.
2. **Строю дерево.** Каждый внутренний узел находит свой диапазон ключей и место разделения по [общим префиксам](src/kernels/cu/build_lbvh.cu). [Границы узлов](src/kernels/cu/build_lbvh_bounds.cu) вычисляю от листьев к корню. Когда оба потомка готовы, второй пришедший поток объединяет их границы.
3. **Обхожу дерево.** Для обоих видов лучей использую [явный стек](src/kernels/cu/ray_tracing_render_using_lbvh.cu). Лучу камеры нужен ближайший треугольник. Для проверки затенения достаточно любого пересечения, поэтому поиск можно закончить раньше.

## Сколько занимают построение и обход

| Сцена | Треугольников | Построение LBVH | Трассировка одного кадра |
| :--- | ---: | ---: | ---: |
| Gnome | 764 | 0,110 мс | 16,20 мс |
| San Miguel | 9 980 699 | 11,02 мс | 780,40 мс |
| Powerplant | 12 759 246 | 13,72 мс | 400,75 мс |

Для каждого этапа и каждой сцены я взял медиану десяти запусков на **Tesla V100**. В San Miguel меньше треугольников, чем в Powerplant, но трассировка занимает почти вдвое больше времени.

На **RTX 3050 Laptop GPU** полный перебор треугольников Gnome занял 492,07 мс на кадр. С деревом, построенным на GPU, трассировка заняла **58,69 мс**, а построение — ещё 0,11 мс. Для проверки я подставил дерево, построенное на CPU, и повторил обход на GPU. Изображения с номерами треугольников и затенением совпали побайтово.

## Запуск

Для сборки нужны CMake 3.20 или новее, Ninja, компилятор C++17, GoogleTest, Vulkan SDK с `glslc` и CUDA Toolkit. В параметре `CMAKE_CUDA_ARCHITECTURES` замените `86` на версию Compute Capability вашей видеокарты без точки. [Скрипты для Linux](scripts/linux/) помогут установить зависимости.

```sh
git clone --single-branch --branch task08 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_linear_bvh
./build/main_linear_bvh 0
```

Последний аргумент `0` — номер устройства CUDA. Укажите номер своего устройства.

Модель Gnome уже в репозитории. Для больших сцен распакуйте [Powerplant](https://casual-effects.com/g3d/data10/research/model/powerplant/powerplant.zip) в `data/powerplant/powerplant.obj`, а [San Miguel](https://casual-effects.com/g3d/data10/research/model/San_Miguel/San_Miguel.zip) — в `data/san-miguel/san-miguel.obj`.

Если доступен только Gnome, [программа](src/main_linear_bvh.cpp) сохранит изображения в `results/gnome/framebuffer_*_with_gpu_lbvh.bmp`, а затем сообщит `Results are incomplete!`. Для полного сравнения нужны все три сцены.

---

[← Разреженные матрицы](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task07/README_RU.md) · [Все проекты](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Анимация на GLSL →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/README_RU.md)

[Исходное задание ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task08)
