# SVS Fix

**Neptunia: Sisters VS Sisters** · Windows x64 · Steam build 11797782 · by Frenodin

[**Download for Windows**](https://github.com/Frenodin/neptunia-svs-fix/releases/latest) · [First flight](#first-flight) · [**На русском**](#русское-описание) · [Report a problem](https://github.com/Frenodin/neptunia-svs-fix/issues)

![Nepgear leads her HDD party over Geo Frontier Hill](media/party.gif)

Take off with your favorite party and explore familiar dungeons from above. SVS Fix brings HDD transformations and party flight to exploration. It also lets you tune the camera, character physics, shadows and reflections while you play.

### First flight

1. **Close the game.** Download the `Setup-x64.exe` installer under [Releases → Assets](https://github.com/Frenodin/neptunia-svs-fix/releases/latest). The source archives contain the files from this page.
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

| Noire in Planeptune | Vert on Floating Island |
|---|---|
| ![Noire flies past the buildings in Planeptune](media/planeptune.gif) | ![Vert flies above the glowing ruins on Floating Island](media/island.gif) |

### Explore in HDD

- **Build a flight team.** Choose field forms independently for Neptune, Noire, Blanc, Vert, Nepgear, Uni, Rom and Ram. Companions in HDD follow the leader into the air and back down. Adjust speed and maximum altitude in Flight.
- **See the transformation.** The leader can play the full sequence once per map visit. Animation and voice with sound effects have separate switches. Listen for the thrusters on takeoff and the quieter loop while hovering.
- **Start a battle from a distance.** Lead with Uni in HDD, face a visible enemy and fire. Adjust the rifle’s encounter range in Field HDD.
- **Inspect a costume.** Switch to the orbit camera, adjust distance and height, then try changing the clearance between hair and clothing. Secondary chest motion is adjustable for supported outfits and for Neptune, Noire and Vert in HDD.
- **Set up a controller.** Choose Xbox, DualShock or DualSense button icons, swap mappings and set your own transformation shortcut.

<details>
<summary>Watch Vert turn and stop in HDD · Физика волос Верт при повороте и остановке</summary>

![Vert’s ponytail follows the turn and settles as she stops](media/hair.gif)

</details>

### Tune the image

| Floor reflections off | Floor reflections on |
|---|---|
| [![Tile floor without the reflection pass](media/tiles-off.jpg)](media/tiles-off.jpg) | [![Party and shelves reflected on the same tiles](media/tiles-on.jpg)](media/tiles-on.jpg) |

The two screenshots use the same camera angle. Look under the party and along the shelves. Try **F11 → Reflections** on a glossy floor and adjust strength, resolution and blur separately. Matte surfaces can stay matte.

[![English F11 menu showing floor and HDD armor settings](media/f11-en.jpg)](media/f11-en.jpg)

- **Graphics** includes shadow resolution, distance, cascades and softness, draw distance, LOD detail, graphics presets, FXAA, SMAA and supported multisampling.
- **GPU options** work independently. Floor projection and supported HDD hair simulation can use Direct3D 11. The optional **CUDA for HDD Highlights** switch is off by default. It calculates the highlight map for enhanced HDD armor on NVIDIA cards. Enable field reflections and enhanced materials on a supported character to try it. AMD and Intel systems use the CPU for this calculation.
- **Performance** can be compared on the same route. Press **F9** to start a frame-time recording and **F9** again to stop. Frame-rate and VSync settings are in `BepInEx/config/local.svsfix.cfg`.

### Installation help

**Setup 1.0.1 and Planeptune Studio.** [Setup 1.0.1](https://github.com/Frenodin/neptunia-svs-fix/releases/tag/v1.0.1) includes BepInEx Unity IL2CPP. The plug-in in that installer reports 1.0.0 because the update repaired the installer. Missing loader files can be restored when the remaining files match. If Setup reports a conflict, back up your mods and repair or remove the other loader with its own installer. Keep the BepInEx folder intact. Return to Studio Setup and click **Check again**.

**Languages and removal.** The original English Steam game and the Japanese-to-Russian fan translation were tested with the 1.0.0 plug-in. Existing language preferences take priority. Run the same installer to update or uninstall. It keeps saves, settings and a shared loader needed by other plug-ins. Third-party notices are available in Setup.

**Found a bug?** [Open an issue](https://github.com/Frenodin/neptunia-svs-fix/issues) with the map, party leader, input device, steps and a short clip if possible. Check `BepInEx/LogOutput.log` for relevant messages and remove personal paths before sharing.

---

## Русское описание

[**Скачать для Windows**](https://github.com/Frenodin/neptunia-svs-fix/releases/latest) · [Первый полёт](#первый-полёт) · [Сообщить об ошибке](https://github.com/Frenodin/neptunia-svs-fix/issues) · [English](#svs-fix)

**SVS Fix** добавляет в Neptunia: Sisters VS Sisters превращение в HDD и полёт всем отрядом вне боя. В меню **F11** можно менять графику, настраивать камеру и физику персонажей и сразу видеть результат. Меню поддерживает русский и английский языки, изменение масштаба и автоматическое сохранение настроек.

### Первый полёт

1. **Закройте игру.** На [странице релиза](https://github.com/Frenodin/neptunia-svs-fix/releases/latest) раскройте **Assets** и скачайте установщик с окончанием `Setup-x64.exe`. В архивах Source code лежат материалы этой страницы.
2. **Укажите папку игры.** В библиотеке Steam нажмите правой кнопкой на игру и выберите **Управление → Просмотреть локальные файлы**. Укажите в установщике папку с `neptunia-sisters-vs-sisters.exe`. Нажмите **Установить** или **Восстановить**.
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

- **Соберите отряд.** Форма выбирается отдельно для Нептун, Ноар, Блан, Верт, Непгир, Юни, Ром и Рам. Спутницы в HDD взлетают и садятся вместе с лидером. [Посмотрите полёт над лесом](media/party.gif), [улицами Планептуна](media/planeptune.gif) и [парящим островом](media/island.gif).
- **Включите полное превращение.** Лидер может показать его один раз за посещение карты. Анимация и звук с голосом настраиваются отдельно. При взлёте слышен запуск двигателей, при зависании звук становится тише.
- **Начните бой выстрелом.** Поставьте Юни в HDD во главе отряда, наведитесь на видимого противника и выстрелите. Дальность начала боя меняется в разделе «HDD вне боя».
- **Рассмотрите костюм.** В обзорной камере меняйте расстояние и высоту. [Посмотрите, как движутся волосы Верт при повороте и остановке](media/hair.gif). В настройках физики можно задать зазор между волосами и одеждой, а также настроить физику груди для поддерживаемых костюмов и HDD-форм Нептун, Ноар и Верт.
- **Подберите управление.** Доступны значки Xbox, DualShock и DualSense, переназначение кнопок и выбор комбинации для превращения.

### Графика и производительность

[![Русское меню F11 с настройками отражений и материалов брони](media/f11-ru.jpg)](media/f11-ru.jpg)

- **Отражения.** Сравните одну и ту же плитку [без отражений](media/tiles-off.jpg) и [с отражениями](media/tiles-on.jpg). Посмотрите на пол под отрядом и вдоль стеллажей. Силу, разрешение и размытие можно менять отдельно. Матовые поверхности при этом могут оставаться матовыми.
- **Графика.** Настройте разрешение, дальность, каскады и мягкость теней, дальность прорисовки и детализацию объектов. Доступны готовые профили, FXAA, SMAA и поддерживаемые режимы мультисэмплинга.
- **Видеокарта.** Проекция отражений пола и физика поддерживаемых HDD-причёсок используют Direct3D 11 и включаются отдельно. На NVIDIA можно задействовать CUDA для расчёта карты бликов улучшенной HDD-брони. Эта опция по умолчанию выключена. Для проверки включите отражения на карте и улучшенные материалы у поддерживаемой героини. На AMD и Intel карту бликов рассчитывает процессор.
- **Время кадра.** Нажмите **F9** в начале маршрута и ещё раз в конце. Повторите маршрут с другими настройками для сравнения. Лимит кадров и VSync задаются в `BepInEx/config/local.svsfix.cfg`.

### Установка и помощь

**Загрузчик и Planeptune Studio.** [Установщик 1.0.1](https://github.com/Frenodin/neptunia-svs-fix/releases/tag/v1.0.1) включает BepInEx Unity IL2CPP. В журнале игры указана версия плагина 1.0.0, поскольку в этом обновлении изменился только установщик. Он восстанавливает недостающие файлы загрузчика, если остальные компоненты совпадают. При конфликте сохраните копию модов и восстановите или удалите сторонний загрузчик его установщиком. Не удаляйте папку BepInEx целиком. Вернитесь в установщик Studio и нажмите **Проверить**.

**Совместимость и удаление.** Плагин 1.0.0 проверен на оригинальной английской Steam-версии и на русском переводе с японского. Сохранённые настройки языка имеют приоритет. Для обновления или удаления снова запустите установщик. Ваши настройки и сохранения останутся на месте. Общий загрузчик также останется, если нужен другим плагинам. Сведения о сторонних компонентах доступны в окне установки.

**Нашли ошибку?** [Создайте обращение](https://github.com/Frenodin/neptunia-svs-fix/issues). Укажите карту, лидера отряда, устройство ввода и порядок действий. По возможности добавьте короткое видео и нужные строки из `BepInEx/LogOutput.log`. Перед отправкой уберите из журнала личные пути.
