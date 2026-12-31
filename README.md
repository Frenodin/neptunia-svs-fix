# SVS Fix

**Neptunia: Sisters VS Sisters** · Windows x64 · Steam build 11797782 · by Frenodin

[**Download SVS Fix 1.0.3 for Windows**](https://github.com/Frenodin/neptunia-svs-fix/releases/download/v1.0.3/SVS-Fix-1.0.3-Setup-x64.exe) · [Release notes](https://github.com/Frenodin/neptunia-svs-fix/releases/tag/v1.0.3) · [First flight](#first-flight) · [F11 menu](#f11-menu) · [**На русском**](#русское-описание) · [Report a problem](https://github.com/Frenodin/neptunia-svs-fix/issues)

Take off with your favorite party and explore familiar dungeons from above. SVS Fix brings HDD transformations and party flight to exploration. It also lets you tune the camera, character physics, shadows and reflections while you play.

### What's new in 1.0.3

- **HDD flight.** You can jump again after landing and switching back to human form.
- **Movement and camera.** Smoother motion between physics updates reduces camera jolts when you run against a wall.
- **Floor reflections.** Reflections follow close-ups in the F5 orbit camera. Floor detection now accounts for changes in elevation on Planeptune sidewalks, tower floors, raised platforms and rifts.
- **F11 menu.** All seven sections have a new layout inspired by the game. Change the scale or switch between English and Russian. This update also fixes a drawing error that could prevent the menu from opening.
- **Performance.** SVS Fix saves its settings once during startup and checks newly loaded areas without rescanning the entire map. Rust handles parts of the calculations for draw distance, reflections, camera tracking and hair contact with clothing. Draw distance and reflection resolution are unchanged.

> **Upgrading from 1.0.2?** Close the game, run the 1.0.3 installer and choose **Repair / update**. Your settings are kept. If you use other BepInEx mods, back them up before updating the shared loader.

### Screenshots

| [![Vert · Planeptune](screenshots/vert-planeptune.png)](screenshots/vert-planeptune.png)<br>**Vert · Planeptune**<br>Верт в Планептуне | [![Noire · Floating Island](screenshots/noire-floating-island.png)](screenshots/noire-floating-island.png)<br>**Noire · Floating Island**<br>Ноар на Парящем острове |
|:---:|:---:|
| [![Neptune · Lakeshore](screenshots/neptune-lakeshore.png)](screenshots/neptune-lakeshore.png)<br>**Neptune · Lakeshore**<br>Нептун у озера | [![Uni · Gamindustri Graveyard](screenshots/uni-gamindustri-graveyard.png)](screenshots/uni-gamindustri-graveyard.png)<br>**Uni · Gamindustri Graveyard**<br>Юни на Кладбище Гейминдустрии |
| [![Blanc · Crystal Cavern](screenshots/blanc-crystal-cavern.png)](screenshots/blanc-crystal-cavern.png)<br>**Blanc · Crystal Cavern**<br>Блан в пещере с кристаллами | [![Ram · Laboratory](screenshots/ram-laboratory.png)](screenshots/ram-laboratory.png)<br>**Ram · Laboratory**<br>Рам в лаборатории |

### F11 menu

Select a screenshot to view it at full resolution (2560 × 1440).

**Field HDD**<br>[![Choose normal or HDD form for each of the eight characters](screenshots/f11/en/hdd.png)](screenshots/f11/en/hdd.png)

| **Flight**<br>[![Flight speed, altitude limit and controls](screenshots/f11/en/flight.png)](screenshots/f11/en/flight.png) | **Graphics**<br>[![Shadow resolution, anti-aliasing and draw distance](screenshots/f11/en/graphics.png)](screenshots/f11/en/graphics.png) |
|:---:|:---:|
| **Reflections**<br>[![Floor reflection strength, resolution and blur](screenshots/f11/en/reflections.png)](screenshots/f11/en/reflections.png) | **Costume Physics**<br>[![Costume motion and HDD hair physics](screenshots/f11/en/physics.png)](screenshots/f11/en/physics.png) |
| **Camera**<br>[![Orbit camera distance, height and shortcuts](screenshots/f11/en/camera.png)](screenshots/f11/en/camera.png) | **Controller**<br>[![Controller icons and button mappings](screenshots/f11/en/controller.png)](screenshots/f11/en/controller.png) |

### First flight

1. **Close the game.** Download [SVS-Fix-1.0.3-Setup-x64.exe](https://github.com/Frenodin/neptunia-svs-fix/releases/download/v1.0.3/SVS-Fix-1.0.3-Setup-x64.exe) or find the installer under **Assets** on the [latest release page](https://github.com/Frenodin/neptunia-svs-fix/releases/latest).
2. **Select the game folder.** In your Steam Library, right-click the game and choose **Manage → Browse local files**. Select the folder containing `neptunia-sisters-vs-sisters.exe` in Setup. Choose **Install** or **Repair / update**.
3. **Launch through Steam.** On a clean installation, BepInEx prepares its libraries on the first launch. Load a field map and press **F11 → Field HDD**. Enable HDD for the leader and each companion you want in the air.
4. **Close the menu and hold Page Up.** Try a short climb over open ground, then move forward and hold Shift. Release Shift to cruise. Hold Left Ctrl to land.

| Action | Keyboard | Controller defaults |
|---|---|---|
| Choose each character’s form | F11 → Field HDD | LB + RB or L1 + R1 toggles the leader |
| Take off and climb | Page Up | RT / R2 when available |
| Descend and land | Left Ctrl or Page Down | LT / L2 |
| Boost while moving | Hold Shift | Hold the left stick button (L3) |
| Toggle the orbit camera | F5 | L3 + R3 |

**Check F11 → Flight** if your controller uses a different layout. The mod looks for a free climb button when the game already uses the right trigger. The menu saves your changes automatically. You can switch languages and change the menu scale at the top.

### Explore in HDD

- **Build a flight team.** Choose field forms independently for Neptune, Noire, Blanc, Vert, Nepgear, Uni, Rom and Ram. Companions in HDD follow the leader into the air and back down. Adjust speed and maximum altitude in Flight.
- **Stay airborne.** Closing the party menu restores your altitude on the same map. Fly up stairs without landing on each level. Switch off HDD in flight to descend and change form on touchdown. Press the shortcut again to cancel the descent.
- **See the transformation.** The leader can play the full sequence once per map visit. Animation and voice with sound effects have separate switches. Listen for the thrusters on takeoff and the quieter loop while hovering.
- **Start a battle from a distance.** Lead with Uni in HDD, face a visible enemy and fire. Adjust the rifle’s encounter range in Field HDD.
- **Inspect a costume.** Switch to the orbit camera, adjust distance and height, then try changing the clearance between hair and clothing. Secondary chest motion is adjustable for supported outfits and for Neptune, Noire and Vert in HDD.
- **Set up a controller.** Choose Xbox, DualShock or DualSense button icons, swap mappings and set your own transformation shortcut.

### Tune the image

Try **F11 → Reflections** on a glossy floor and adjust strength, resolution and blur separately. Matte surfaces can stay matte.

- **Graphics** includes shadow resolution, distance, cascades and softness, draw distance, LOD detail, graphics presets, FXAA, SMAA and supported multisampling.
- **GPU options** work independently. Floor projection and supported HDD hair simulation can use Direct3D 11. The optional **CUDA for HDD Highlights** switch is off by default. It calculates the highlight map for enhanced HDD armor on NVIDIA cards. Enable field reflections and enhanced materials on a supported character to try it. AMD and Intel systems use the CPU for this calculation.
- **Performance** can be compared on the same route. Press **F9** to start a frame-time recording and **F9** again to stop. Frame-rate and VSync settings are in `BepInEx/config/local.svsfix.cfg`.

### Installation help

**Loader and repair.** Setup includes BepInEx 6 build 794 for Unity IL2CPP, Il2CppInterop 1.6.0, Doorstop 4.6.0 and .NET 6.0.36. Choose **Repair / update** to restore missing files. If Setup reports a conflict, back up your mods and use the original installer to repair the conflicting loader. Keep the BepInEx folder intact. If Planeptune Studio prompted you to install SVS Fix, return to its setup window and choose **Check again**.

**Languages and removal.** The mod menu supports English and Russian. You can switch languages independently of the game. Run the same installer to remove SVS Fix. It keeps saves, settings and a shared loader needed by other plug-ins. Third-party notices are available in Setup.

**Found a bug?** [Open an issue](https://github.com/Frenodin/neptunia-svs-fix/issues) with the map, party leader, input device, steps and a short clip if possible. Check `BepInEx/LogOutput.log` for relevant messages and remove personal paths before sharing.

---

## Русское описание

[**Скачать SVS Fix 1.0.3 для Windows**](https://github.com/Frenodin/neptunia-svs-fix/releases/download/v1.0.3/SVS-Fix-1.0.3-Setup-x64.exe) · [Список изменений](https://github.com/Frenodin/neptunia-svs-fix/releases/tag/v1.0.3) · [Скриншоты](#screenshots) · [Первый полёт](#первый-полёт) · [Меню F11](#меню-f11) · [Сообщить об ошибке](https://github.com/Frenodin/neptunia-svs-fix/issues) · [English](#svs-fix)

**SVS Fix** добавляет в Neptunia: Sisters VS Sisters превращение в HDD и полёт всем отрядом вне боя. В меню **F11** можно менять графику, настраивать камеру и физику персонажей и сразу видеть результат. Меню поддерживает русский и английский языки, изменение масштаба и автоматическое сохранение настроек.

### Что нового в 1.0.3

- **Полёт в HDD.** После посадки и возврата в обычную форму снова можно прыгать.
- **Движение и камера.** Персонаж и камера двигаются плавнее между шагами физики. Если при беге упереться в стену, камера меньше дёргается.
- **Отражения на полу.** В режиме обзора F5 отражения следуют за камерой даже на близком расстоянии. Мод точнее определяет высоту пола на тротуарах Планептуна, этажах башни, приподнятых площадках и в разломах.
- **Меню F11.** Все семь разделов оформлены в стиле игры. Можно менять масштаб и переключаться между русским и английским. Исправлена ошибка отрисовки, из-за которой меню могло не открываться.
- **Производительность.** При запуске мод сохраняет настройки один раз. При подгрузке участков проверяет новые объекты без повторного обхода всей карты. Часть расчётов дальности прорисовки, отражений, движения камеры и контакта волос с одеждой перенесли на Rust. Дальность прорисовки и разрешение отражений сохранены.

> **Обновляетесь с 1.0.2?** Закройте игру, запустите установщик 1.0.3 и нажмите **Обновить / восстановить**. Настройки сохранятся. Если используете другие моды BepInEx, сделайте их резервную копию перед обновлением общего загрузчика.

### Меню F11

Нажмите на скриншот, чтобы открыть его в полном разрешении (2560 × 1440).

**HDD вне боя**<br>[![Выбор обычной или HDD-формы для восьми героинь](screenshots/f11/ru/hdd.png)](screenshots/f11/ru/hdd.png)

| **Полёт**<br>[![Скорость, предел высоты и управление полётом](screenshots/f11/ru/flight.png)](screenshots/f11/ru/flight.png) | **Графика**<br>[![Тени, сглаживание и дальность прорисовки](screenshots/f11/ru/graphics.png)](screenshots/f11/ru/graphics.png) |
|:---:|:---:|
| **Отражения**<br>[![Сила, разрешение и размытие отражений на полу](screenshots/f11/ru/reflections.png)](screenshots/f11/ru/reflections.png) | **Физика костюмов**<br>[![Настройки физики костюмов и волос в HDD](screenshots/f11/ru/physics.png)](screenshots/f11/ru/physics.png) |
| **Камера**<br>[![Расстояние, высота и управление обзорной камерой](screenshots/f11/ru/camera.png)](screenshots/f11/ru/camera.png) | **Геймпад**<br>[![Значки геймпада и переназначение кнопок](screenshots/f11/ru/controller.png)](screenshots/f11/ru/controller.png) |

### Первый полёт

1. **Закройте игру.** Скачайте [SVS-Fix-1.0.3-Setup-x64.exe](https://github.com/Frenodin/neptunia-svs-fix/releases/download/v1.0.3/SVS-Fix-1.0.3-Setup-x64.exe) или найдите установщик в разделе **Assets** на [странице последнего релиза](https://github.com/Frenodin/neptunia-svs-fix/releases/latest).
2. **Укажите папку игры.** В библиотеке Steam нажмите правой кнопкой на игру и выберите **Управление → Просмотреть локальные файлы**. Укажите в установщике папку с `neptunia-sisters-vs-sisters.exe`. Нажмите **Установить** или **Обновить / восстановить**.
3. **Запустите игру через Steam.** Первый запуск может занять больше времени, пока BepInEx готовит библиотеки. Войдите в локацию и откройте **F11 → HDD вне боя**. Включите HDD для лидера и каждой спутницы, которая должна лететь вместе с вами.
4. **Закройте меню и удерживайте Page Up.** Наберите высоту на открытом участке. Начните движение и зажмите Shift для рывка. Отпустите Shift, чтобы вернуться к обычной скорости. Для посадки удерживайте левый Ctrl.

| Действие | Клавиатура | Геймпад по умолчанию |
|---|---|---|
| Выбор формы | F11 → HDD вне боя | LB + RB или L1 + R1 меняет форму лидера |
| Взлёт и набор высоты | Page Up | RT / R2, если свободна |
| Снижение и посадка | Левый Ctrl или Page Down | LT / L2 |
| Ускорение в движении | Удерживайте Shift | Удерживайте нажатым левый стик (L3) |
| Обзорная камера | F5 | L3 + R3 |

Если игра уже использует правый триггер, мод подберёт свободную кнопку для взлёта. Текущие назначения, скорость и предел высоты смотрите в **F11 → Полёт**.

### Что попробовать на карте

- **Соберите отряд.** Форма выбирается отдельно для Нептун, Ноар, Блан, Верт, Непгир, Юни, Ром и Рам. Спутницы в HDD взлетают и садятся вместе с лидером.
- **Продолжайте полёт.** После закрытия меню отряда на той же карте высота сохраняется. Над лестницами можно подниматься без промежуточных посадок. Если отключить HDD в воздухе, героиня снизится и сменит форму после касания земли. Повторное нажатие комбинации отменит снижение.
- **Включите полное превращение.** Лидер может показать его один раз за посещение карты. Анимация и звук с голосом настраиваются отдельно. При взлёте слышен запуск двигателей, при зависании звук становится тише.
- **Начните бой выстрелом.** Поставьте Юни в HDD во главе отряда, наведитесь на видимого противника и выстрелите. Дальность начала боя меняется в разделе «HDD вне боя».
- **Рассмотрите костюм.** В обзорной камере меняйте расстояние и высоту. В настройках физики можно задать зазор между волосами и одеждой, а также настроить физику груди для поддерживаемых костюмов и HDD-форм Нептун, Ноар и Верт.
- **Подберите управление.** Доступны значки Xbox, DualShock и DualSense, переназначение кнопок и выбор комбинации для превращения.

### Графика и производительность

- **Отражения.** Силу, разрешение и размытие можно менять отдельно. Матовые поверхности при этом могут оставаться матовыми.
- **Графика.** Настройте разрешение, дальность, каскады и мягкость теней, дальность прорисовки и детализацию объектов. Доступны готовые профили, FXAA, SMAA и поддерживаемые режимы мультисэмплинга.
- **Видеокарта.** Проекция отражений пола и физика поддерживаемых HDD-причёсок используют Direct3D 11 и включаются отдельно. На NVIDIA можно задействовать CUDA для расчёта карты бликов улучшенной HDD-брони. Эта опция по умолчанию выключена. Для проверки включите отражения на карте и улучшенные материалы у поддерживаемой героини. На AMD и Intel карту бликов рассчитывает процессор.
- **Время кадра.** Нажмите **F9** в начале маршрута и ещё раз в конце. Повторите маршрут с другими настройками для сравнения. Лимит кадров и VSync задаются в `BepInEx/config/local.svsfix.cfg`.

### Установка и помощь

**Загрузчик и восстановление.** В комплект входят BepInEx 6 сборки 794 для Unity IL2CPP, Il2CppInterop 1.6.0, Doorstop 4.6.0 и .NET 6.0.36. Чтобы вернуть недостающие файлы, выберите **Обновить / восстановить**. При конфликте сделайте резервную копию модов и восстановите сторонний загрузчик его установщиком. Не удаляйте папку BepInEx целиком. Если установить SVS Fix предложила Planeptune Studio, вернитесь в её установщик и нажмите **Проверить**.

**Язык и удаление.** Язык меню мода можно менять независимо от языка игры. Для удаления SVS Fix снова запустите установщик. Настройки и сохранения останутся на месте. Общий загрузчик также останется, если нужен другим плагинам. Сведения о сторонних компонентах доступны в окне установки.

**Нашли ошибку?** [Создайте обращение](https://github.com/Frenodin/neptunia-svs-fix/issues). Укажите карту, лидера отряда, устройство ввода и порядок действий. По возможности добавьте короткое видео и нужные строки из `BepInEx/LogOutput.log`. Перед отправкой уберите из журнала личные пути.
