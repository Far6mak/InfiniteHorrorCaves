# Changelog

Все значимые изменения проекта фиксируются здесь.
Формат: [Keep a Changelog](https://keepachangelog.com/ru/), версиирование: [SemVer](https://semver.org/lang/ru/).

## [Unreleased]

### Added
- Инициализация репозитория: `README.md`, `AGENTS.md`, `CHANGELOG.md`, `.gitignore`.
- Игровая документация: концепция Infinite Horror: Caves (см. `docs/GDD.md`).
- `place/InfiniteHorrorCaves.rbxlx` — первый импорт плейса (пустой проект из Roblox Studio).
- Задача 1 «CaveGenerator» (Фаза 1): модуль `CaveConfig` (сид, чанк 32×32, клетка 4 studs, константы CA и стриминга), `CaveGenerator` (детерминированная сетка пещер: cellular automata + random-walk тоннели + симметричные проходы на границах чанков + гарантия связности flood fill от якоря), `ChunkBuilder` (сборка геометрии чанка из Parts со жадным слиянием стен), серверный `Main` (стартовые чанки 3×3 вокруг (0,0), спавн игроков в якорной точке).
- Задача 2 «ChunkManager» (Фаза 1): серверный модуль `ChunkManager` — реестр активных чанков (`ensureChunk`/`unloadChunk`/`isLoaded`/`bootstrap`), фоновый цикл (тик 0.25 с) трекинга игроков: догрузка в радиусе ViewRadius=2 вокруг каждого игрока с приоритетом ближних (макс. 2 чанка/тик), выгрузка чанков дальше UnloadRadius=4 от всех игроков (кооп 1–4, D003). Мир бесконечный: повторная генерация выгруженного чанка бит-в-бит детерминирована.
- `Main` переписан: bootstrap 5×5 чанков вокруг (0,0) через `ChunkManager` + запуск фонового стриминга; спавн игроков в якоре (0,0) без изменений.
- Задача «SimpleCharacter» (Фаза 1): кастомный минимальный риг вместо дефолтного аватара — модуль `SimpleCharacter` (ServerScriptService): тёмная фигура из невидимого `HumanoidRootPart` (2×2×1) + `Body` (коллизии) + `Head`-шар (фокус камеры), суставы `Motor6D` («RootJoint», «Neck»). Спавн вручную: `Players.CharacterAutoLoads = false` (в `Main` и свойстве сервиса Players), сетевое владение персонажем у игрока, респавн через 3 с после смерти. Камера от первого лица: `StarterPlayer.CameraMode = LockFirstPerson` — своё тело скрыто встроенной логикой Roblox, другие игроки (кооп, D003) видят фигуру.
- Базовые механики «Здоровье и выносливость» (Фаза 1):
  - `StaminaService` (ServerScriptService): выносливость 100, расход 20/с при беге с движением, регенерация 15/с после 1 с покоя, скорость 16 → 24 studs/s; сервер авторитетен (атрибуты `Stamina`, `StaminaMax`, `Sprinting` + `Remotes/SetSprinting`), сброс при смерти/респавне.
  - `SurvivalHud` (StarterPlayerScripts): HUD слева сверху — красная полоса здоровья (`Humanoid.Health`) и тёмно-зелёная выносливость под ней, значения числом; бег на LeftShift/RightShift.
- `Main`: запускает `StaminaService` после bootstrap чанков и старта стриминга.
- Персонаж (Фаза 1): `SimpleCharacter` — низкий риг (невидимый HRP + Torso 1.8×2.4×1.2 + Head-шар 1.2), R6-суставы, высота ≈3.6 studs; ручной спавн в `Main` через `Player.Character`, network ownership игроку, респавн через `Players.RespawnTime`; камера `LockFirstPerson` (`StarterPlayer.CameraMode` + `Player.CameraMode`). HUD и `StaminaService` перепривязываются по изменению `Player.Character`.
- Фонарь (Фаза 1): `SimpleCharacter` — короткая правая рука + фонарь (корпус, голова, неоновая линза, `SpotLight` Range 45/Angle 65 с тенями); `FlashlightService` — батарея 360 с (6 минут), замена по R из стартового запаса 3, вкл/выкл по F; атрибуты `Battery`/`Batteries`/`FlashlightOn`; HUD — маленькая белая полоса заряда под выносливостью и счётчик `×N`; в первом лице рука/фонарь принудительно видимы.

### Decisions
- D003 принято (владелец): мультиплеер — кооп, общий мир, сервер 1–4 игрока.

### Changed
- Производительность bootstrap: `Main` больше не грузит 5×5 чанков синхронно — якорный чанк сразу, остальные через `ChunkManager.prefetch` (очередь, `ChunksPerTick` = 2, `BootstrapRadius` = 2). Добавлен замер `writeChunk` с логом чанков медленнее 25 мс.
- Освещение: `Lighting.Technology` = Future, тёмная атмосфера (Ambient 0.04/0.04/0.05, Brightness 0.7, TimeOfDay 00:00, FogEnd 150, EnvironmentDiffuseScale 0.3 / Specular 0.15) и плотная тёмная `Atmosphere` (Density 0.55); пещеры больше не выглядят как дневной карьер.
- Фонарь: направление света привязано к камере — в первом лице клиент поворачивает руку (`Motor6D` «Right Shoulder») по `Camera.CFrame`, луч идёт в центр экрана (D009).
- Фонарь: самодельная геометрия заменена готовой моделью владельца — `ReplicatedStorage/FlashlightModel` (Handle 0.4×0.6×2.4 + FileMesh, 2 звука, SpotLight Range 40 / Angle 90), масштаб 0.75 под низкий риг. Из модели удалены Tool-обёртка и посторонние скрипты (`LocalScript`-тумблер, Studio-only `Runtime`/`ScreenBuilder`/InputBinding, ~22k строк), StarterPack очищен; звуки `Sound`/`equip` подключены к серверу, свет управляется `FlashlightService`.
- Скорость персонажа снижена: ходьба 16 → 10, бег 24 → 15 studs/s (`SimpleCharacter.WALK_SPEED`, `StaminaService.WALK_SPEED`/`SPRINT_SPEED`, `StarterPlayer.CharacterWalkSpeed`).
- Спавн персонажа в `Main` теперь ручной: `Players.CharacterAutoLoads = false` (и в скрипте, и в свойстве сервиса Players); `LoadCharacter()` вызывается после bootstrap-а террейна, модель ставится `PivotTo` в якорь чанка (0,0) на высоту пола. После смерти персонаж пересоздаётся через `Players.RespawnTime` (3 с). Якорная клетка считается через `CaveConfig.CellSize` вместо магической `4`.
- Политика хранения (решение D001): в GitHub загружаются только `.rbxlx`-файлы плейсов + документация; `.gitignore` больше не игнорирует `.rbxlx`; каталог `src/` (отдельные `.luau`) удалён как несоответствующий политике.
- `.gitignore`: игнор lock-файлов Roblox Studio (`*.lock`).
- Генерация пещер v2: плавная переменная высота потолка 12–24 studs (мировой value noise, квантование шагом 4, толщина плит = шаг) — общая высота пещер снижена (было ровно 40 studs), стены до `CeilMax` без щелей.
- Топология «потоки» вместо 8 спиц к центру: 2 извилистых коридора W-E и 1–2 N-S через якорь чанка, 2 CA-зала с короткими отводками — меньше разветвлений, не лабиринт и не один коридор.
- Геометрия v3 «SmoothTerrain»: чанки пишутся в терраин (`Terrain:WriteVoxels`, 1 воксель = 1 клетка, дробное заполнение) — стены и потолки сглаженные и округлые вместо квадратных Parts. Пол получил плавную карту высот (value noise 0–5 studs, период 16 клеток — мягче потолка, без квантования → непрерывные рампы). `ChunkBuilder` переимован в `TerrainWriter` (выгрузка чанка — `FillRegion` Air); спавн по высоте пола; материал камня Basalt, Part-цвета убраны из `CaveConfig`.

### Removed
- Откат «SimpleCharacter» (временно, вернёмся позже): кастомный риг и первое лицо убраны из плейса — `Main` восстановлен к доработавшей версии (телепорт дефолтного аватара в якорную точку по высоте пола), модуль `SimpleCharacter` удалён из `ServerScriptService`, `StarterPlayer.CameraMode` = Classic, `Players.CharacterAutoLoads` = true. Причина: нерабочий спавн в клиенте при отладке; к упрощённому персонажу и LockFirstPerson вернёмся после стабилизации.
### Fixed

- Читаемость русских комментариев в скриптах: в `CaveGenerator` (одинарная перекодировка) и `ChunkManager` (двойная перекодировка) восстановлен UTF-8 — вместо `РЎРµС‚РєР°` снова `Сетка`. Изменены только строки комментариев, Luau-код не тронут (проверено diff: 19 строк).
- Спавн в породе: из плейса удалены `SpawnLocation` (12×1×12 в точке (0, 0.5, 0) — внутри сплошного массива камня) и `Baseplate` (2048×16×2048, верх на y=0). До фикса автоспавн Roblox ставил персонажа в камень/на плиту, и первые ~0.5 с игрок видел чёрный кадр, пока `Main` не телепортировал его в якорь. В `Main` оставлена защитная проверка `FindFirstChild("Baseplate")` для старых версий плейса.
- `README.md`: из файла удалены случайные NUL-байты, из-за которых git считал его бинарным, а GitHub не рендерил Markdown (текст сливался в одну строку).
- `.rbxlx`: исходники Luau внутри `ProtectedString` требуют XML-экранирования (`<` вместо `<`); после правок скриптов ВСЕГДА проверяй валидность XML (например `[xml](Get-Content -Raw файл)).
- Пещеры v1: сид проходов на N-S границах считался по-разному у соседних чанков — переходы север–юг могли быть заперты; в v2 ключ границы общий (владелец — северный чанк).
- Регрессия при мерже v2: из плейса пропали `ChunkManager` и стриминг — `Main` откатился к задаче 1 (статичные чанки 3×3, выглядели как «ограниченная генерация»). Восстановлено из истории git: `ChunkManager` заново вставлен в `ServerScriptService`, `Main` возвращён к bootstrap 5×5 + бесконечному стримингу вокруг игроков.
- Регрессия «SimpleCharacter»: при переписывании `Main` потерян `require()` у `CaveGenerator` — вызов `CaveGenerator.anchorPosition` на ModuleScript-объекте ронял `Main` до спавна персонажа (терраин bootstrap успевал, но камера оставалась без субъекта: «пустота» и залоченный по центру курсор первого лица). Восстановлен `require(ReplicatedStorage:WaitForChild("CaveGenerator"))`.

