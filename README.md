# SVS Fix

**Neptunia: Sisters VS Sisters · Windows x64 · Steam build 11797782**

[Download the Windows installer](https://github.com/Frenodin/neptunia-svs-fix/releases/latest) · [Русское описание](#русское-описание)

Fly over a dungeon with your party in HDD form, switch to an orbit camera to inspect a costume, or tune reflections while standing on the very floor you want to change. SVS Fix puts these controls in an English or Russian **F11** menu and saves your choices automatically.

### What you can do

| Feature | In game |
|---|---|
| HDD exploration & flight | Choose a field form for each goddess and candidate. See the leader’s full transformation once per map visit, with optional sound and voice. HDD companions take off and land with the leader. Adjust flight speed and altitude, or hold boost for a forward dash, sustained flight pose and speed effect. |
| Field encounters | As HDD Uni, aim at a visible enemy and fire to start a battle. The rifle’s encounter range is adjustable. |
| Hair & costume physics | Adjust secondary chest motion for supported regular outfits and the HDD forms of Neptune, Noire and Vert. Tune the gap between hair and clothing. Supported HDD hair can run on the CPU or through Direct3D 11 compute. |
| Graphics & draw distance | Adjust shadow resolution, distance, cascades and softness. Choose FXAA, SMAA or supported multisampling, tune object draw distance and LOD detail, and switch between graphics presets. |
| Reflections & HDD armor | Adjust floor reflection strength, resolution and blur. Select original or enhanced HDD armor materials for supported characters. Floor projection has its own GPU switch. On NVIDIA, a separate CUDA switch computes the highlight map for enhanced HDD materials. |
| Camera & controller | Inspect your character with a distance- and height-adjustable orbit camera. Choose Xbox, DualShock or DualSense button prompts, swap controller bindings and set a field transformation shortcut. |
| Frame pacing & diagnostics | The configuration file includes frame-rate and VSync controls. F9 starts or stops a frame-time capture for comparing the same route with different settings. |

### Using Planeptune Studio?

This is the SVS Fix for **Neptunia: Sisters VS Sisters** by **Frenodin**. [Download Setup 1.0.1](https://github.com/Frenodin/neptunia-svs-fix/releases/download/v1.0.1/SVS-Fix-1.0.1-Setup-x64.exe). It includes BepInEx Unity IL2CPP. The in-game plug-in still reports 1.0.0.

If Setup 1.0.0 reported an incomplete loader, close the game and run Setup 1.0.1. It can restore missing files when the remaining loader components match. If it reports a conflict, keep a backup and use the original loader's installer to repair or remove it. Do not delete the whole BepInEx folder. Return to Studio Setup and click **Check again**.

### Install and try your first flight

1. Close the game and run **SVS-Fix-1.0.1-Setup-x64.exe** from the release. Select the folder containing `neptunia-sisters-vs-sisters.exe`. The installer includes the loader for a clean game. For an existing standalone installation, click **Repair / update**.
2. Launch the game normally. The first launch on a clean installation can take longer while BepInEx prepares its libraries. Load a field map, press **F11**, open **Field HDD** and select HDD for the leader. Select HDD for the companions you want to fly with.
3. Close the menu. Use **Page Up** to climb, **Left Ctrl** or **Page Down** to descend, and hold **Shift** or **L3** while moving to boost. Hold descend to land. The **Flight** page shows the current controller bindings.

**CUDA is optional and off by default.** To try it on an NVIDIA card, enable field reflections, choose enhanced HDD armor for a supported character, then open **F11 → Reflections → CUDA for HDD Highlights**. Turning it off restores CPU calculation. AMD and Intel systems use the CPU path for this effect. GPU floor projection and supported GPU hair physics use Direct3D independently.

**Compatibility.** Version 1.0.0 was tested on the original English Steam game and the Japanese-to-Russian fan translation. The mod picks initial menu and Russian caption settings from the installed game data. Existing preferences take priority. On a GeForce RTX 4070 SUPER, both editions completed the CUDA off → on → off check in the field.

**Maintenance.** Run the same EXE to update or uninstall. It preserves game saves and user settings, and keeps a shared loader when other plug-ins need it. Configuration is in `BepInEx/config/local.svsfix.cfg`. For troubleshooting, use `BepInEx/LogOutput.log`. Third-party notices are available inside Setup.

## Русское описание

[Скачать установщик Windows](https://github.com/Frenodin/neptunia-svs-fix/releases/latest)

SVS Fix добавляет в **Neptunia: Sisters VS Sisters** полёт отряда в HDD вне боя. В одной локации можно взлететь вместе со спутницами, рассмотреть героиню обзорной камерой и сразу увидеть, как выбранные настройки меняют волосы, броню и отражения. Меню открывается по **F11**, поддерживает русский и английский языки, изменение масштаба и автосохранение настроек.

### Возможности

| Раздел | Что меняется в игре |
|---|---|
| HDD вне боя и полёт | Выбирайте форму каждой богини и кандидатки на карте. Полное превращение лидера со звуком и голосом можно увидеть один раз за посещение локации. Спутницы в HDD взлетают и садятся вместе с лидером. Скорость и предельная высота регулируются. При ускорении героиня делает рывок вперёд и удерживает полётную позу с эффектом скорости. |
| Начало боя | Юни в HDD может начать бой выстрелом по видимому противнику в прицеле. Дальность задаётся в меню. |
| Волосы и костюмы | Настраивайте физику груди для поддерживаемых обычных костюмов и HDD-форм Нептун, Ноар и Верт. Можно изменить зазор между прядями и одеждой, а для поддерживаемых HDD-причёсок выбрать расчёт на CPU или через Direct3D 11 на GPU. |
| Графика и дальность | Настраивайте разрешение, дальность, каскады и мягкость теней. Выбирайте FXAA, SMAA или доступное мультисэмплирование, меняйте дальность объектов и детализацию LOD, применяйте наборы настроек графики. |
| Отражения и броня HDD | Регулируйте силу, разрешение и размытие отражений пола. У поддерживаемых героинь можно выбрать исходные или улучшенные материалы HDD-брони. Проекция пола на GPU и расчёт карты бликов брони через NVIDIA CUDA включаются отдельно. |
| Камера и геймпад | Обзорная камера позволяет менять расстояние и высоту точки обзора. Доступны значки Xbox, DualShock и DualSense, обмен назначениями кнопок и своя комбинация для смены формы на карте. |
| Частота кадров и диагностика | В конфигурации доступны лимит кадров/с и VSync. Клавиша F9 начинает и завершает запись времени кадра для сравнения двух проходов по одному маршруту. |

### Для пользователей Planeptune Studio

Это SVS Fix от **Frenodin** для **Neptunia: Sisters VS Sisters**. [Скачать установщик 1.0.1](https://github.com/Frenodin/neptunia-svs-fix/releases/download/v1.0.1/SVS-Fix-1.0.1-Setup-x64.exe). BepInEx Unity IL2CPP уже в комплекте. Версия игрового плагина остаётся 1.0.0.

Если раньше появлялась ошибка неполного загрузчика, закройте игру и запустите установщик 1.0.1. Он восстановит недостающие файлы при совпадении остальных компонентов. При конфликте сохраните копию модов и восстановите или удалите сторонний загрузчик его установщиком. Не удаляйте папку BepInEx целиком. В установщике Studio нажмите **Проверить**.

### Установка и первый полёт

1. Закройте игру и запустите **SVS-Fix-1.0.1-Setup-x64.exe** со страницы релиза. Выберите папку с `neptunia-sisters-vs-sisters.exe`. Для чистой игры загрузчик входит в комплект. Если SVS Fix уже установлен отдельным установщиком, появится кнопка **Восстановить**.
2. Запустите игру. На чистой копии первый запуск может занять больше времени из-за подготовки библиотек BepInEx. Загрузите локацию, откройте **F11 → HDD вне боя** и выберите HDD для лидера и спутниц, которые должны лететь вместе с ним.
3. Закройте меню. **Page Up** поднимает отряд, **левый Ctrl** или **Page Down** снижают его. Для ускорения удерживайте **Shift** или **L3** во время движения. Для посадки удерживайте снижение до земли. Текущие кнопки геймпада показаны в разделе **Полёт**.

**CUDA по умолчанию выключена.** Чтобы увидеть её в действии на NVIDIA, включите отражения на карте, выберите улучшенную HDD-броню поддерживаемой героини и откройте **F11 → Отражения → CUDA для бликов HDD**. После выключения расчёт возвращается на процессор. На AMD и Intel для этой задачи используется CPU. Проекция пола и поддерживаемая физика волос на GPU работают через Direct3D независимо от CUDA.

**Совместимость.** Версия 1.0.0 проверена на исходной английской игре и Steam-копии с фанатским переводом с японского на русский. При первом запуске мод подбирает язык меню и состояние русских субтитров по ресурсам игры. Ранее сохранённые настройки имеют приоритет. На GeForce RTX 4070 SUPER в обеих версиях проверено переключение CUDA в локации по циклу «выкл. → вкл. → выкл.».

**Обновление и удаление.** Снова запустите тот же EXE. Установщик сохраняет настройки, игровые сохранения и загрузчик, если он нужен другим плагинам. Конфигурация находится в `BepInEx/config/local.svsfix.cfg`, журнал запуска — в `BepInEx/LogOutput.log`. Лицензии сторонних компонентов доступны в окне установщика.
