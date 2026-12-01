# Changelog

Все значимые изменения проекта фиксируются здесь.
Формат: [Keep a Changelog](https://keepachangelog.com/ru/), версиирование: [SemVer](https://semver.org/lang/ru/).

## [Unreleased]

### Added
- Инициализация репозитория: `README.md`, `AGENTS.md`, `CHANGELOG.md`, `.gitignore`.
- Игровая документация: концепция Infinite Horror: Caves (см. `docs/GDD.md`).
- `place/InfiniteHorrorCaves.rbxlx` — первый импорт плейса (пустой проект из Roblox Studio).
- Задача 1 «CaveGenerator» (Фаза 1): модуль `CaveConfig` (сид, чанк 32×32, клетка 4 studs, константы CA и стриминга), `CaveGenerator` (детерминированная сетка пещер: cellular automata + random-walk тоннели + симметричные проходы на границах чанков + гарантия связности flood fill от якоря), `ChunkBuilder` (сборка геометрии чанка из Parts со жадным слиянием стен), серверный `Main` (стартовые чанки 3×3 вокруг (0,0), спавн игроков в якорной точке).

### Decisions
- D003 принято (владелец): мультиплеер — кооп, общий мир, сервер 1–4 игрока.

### Changed
- Политика хранения (решение D001): в GitHub загружаются только `.rbxlx`-файлы плейсов + документация; `.gitignore` больше не игнорирует `.rbxlx`; каталог `src/` (отдельные `.luau`) удалён как несоответствующий политике.
- `.gitignore`: игнор lock-файлов Roblox Studio (`*.lock`).

### Fixed
- `README.md`: из файла удалены случайные NUL-байты, из-за которых git считал его бинарным, а GitHub не рендерил Markdown (текст сливался в одну строку).
- `.rbxlx`: исходники Luau внутри `ProtectedString` требуют XML-экранирования (`&lt;` вместо `<`); после правок скриптов ВСЕГДА проверяй валидность XML (например `[xml](Get-Content -Raw файл)`).
