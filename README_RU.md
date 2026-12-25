[English](README.md) · **Русский** · [← Галерея GPU](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md) · [Код](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) · CUDA · [Замеры V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011)

# Программная растеризация на CUDA

Я сократил время отрисовки двора San Miguel из **9,98 млн треугольников** с 75,03 до **9,07 мс** на Tesla V100. Цвет каждого пикселя кодирует нормаль видимой поверхности. На колоннах слева хорошо видно, как меняется направление нормали.

![Двор San Miguel с колоннами, арками и фонтаном. Цвет показывает ориентацию поверхности.](docs/images/san-miguel.webp)

*San Miguel · 9 980 699 треугольников · 3 840 × 2 108 пикселей · ускорение в 8,27 раза.*

## От треугольников к пикселям

1. [Отсекаю и проецирую](src/kernels/cu/prepare_screen_triangles.cu) треугольники на экран. [Конвейер](src/kernels/cu/rasterization_pipeline.cu) подсчитывает, сколько треугольников получилось, вычисляет [смещения](src/kernels/cu/build_offsets.cu) через префиксную сумму и заполняет компактный массив.
2. [Разбиваю экран на тайлы](src/kernels/cu/count_tile_triangles.cu) по 16 × 16 пикселей. Для каждого собираю список треугольников, которые могут его пересечь.
3. [Отрисовываю каждый тайл](src/kernels/cu/rasterize_tiles.cu) одним блоком CUDA. Поток проверяет для своего пикселя треугольники из списка и оставляет ближайший фрагмент.

## Как пропустить лишние проверки

В блоке восемь варпов. Обычно на каждый приходится полоса 16 × 2 пикселя. Для тайлов с длинными списками я перешёл к областям 8 × 4 и отвёл по одному биту маски на каждую область. Если соответствующий бит сброшен, все 32 потока варпа пропускают треугольник.

В [упакованной записи](src/kernels/cu/rasterization_types.cuh) под номер треугольника остаётся 24 бита. Ядро использует маски, только если номера помещаются в 24 бита и в списке тайла не менее 512 записей.

![Карта нормалей Powerplant с тонкими балками и трубами](docs/images/powerplant.webp)

*Powerplant · 12 759 246 треугольников · 3 228 × 1 901 пиксель.*

## Когда оптимизация окупается

| Сцена | [Первая версия](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7464937129) | [Итоговая версия](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011) | Изменение |
| :--- | ---: | ---: | ---: |
| San Miguel | 75,0306 мс | 9,0711 мс | в 8,27 раза быстрее |
| Powerplant | 76,9416 мс | 16,9725 мс | в 4,53 раза быстрее |
| Gnome | 0,8201 мс | 1,3405 мс | в 1,63 раза медленнее |
| **Среднее** | **50,931 мс** | **9,128 мс** | **в 5,58 раза быстрее** |

Для каждой сцены я взял медиану по 100 кадрам на Tesla V100. В последней строке сравнил средние значения трёх медиан. Ускорение учитывает все изменения между двумя версиями. На маленькой модели Gnome из 764 треугольников первая версия остаётся быстрее.

## Сравнение с эталоном на CPU

<p align="center">
  <img src="docs/images/gnome.webp" width="360" alt="Грани модели Gnome раскрашены по направлению нормалей">
</p>

[Проверка](src/main_rasterization.cpp#L339-L343) учитывает пиксель, если хотя бы один цветовой канал отличается от эталона больше чем на единицу. В Gnome и San Miguel таких пикселей не было, в Powerplant их **39 из 6 136 428**. Эту же модель гнома можно посмотреть в [трассировщике лучей](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/README_RU.md).

## Запуск

Для сборки нужны CMake 3.20 или новее, Ninja, компилятор C++17, GoogleTest, Vulkan SDK с `glslc` и CUDA Toolkit. В параметре `CMAKE_CUDA_ARCHITECTURES` замените `86` на версию Compute Capability вашей видеокарты без точки. [Скрипты для Linux](scripts/linux/) помогут установить зависимости.

```sh
git clone --single-branch --branch task10 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_rasterization
./build/main_rasterization 0
```

Последний аргумент `0` — номер видеокарты с поддержкой CUDA и Vulkan. Укажите номер своего устройства.

Модель Gnome уже в репозитории. Для больших сцен распакуйте [Powerplant](https://casual-effects.com/g3d/data10/research/model/powerplant/powerplant.zip) в `data/powerplant/powerplant.obj`, а [San Miguel](https://casual-effects.com/g3d/data10/research/model/San_Miguel/San_Miguel.zip) — в `data/san-miguel/san-miguel.obj`.

После запуска откройте `normals_sw_CUDA.bmp` в каталоге соответствующей сцены внутри `results/`.

---

[← Анимация на GLSL](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/README_RU.md) · [Все проекты](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_RU.md)

[Исходное задание ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task10)
