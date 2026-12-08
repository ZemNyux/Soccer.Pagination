# ⚽ Soccer.Pagination — ASP.NET Core Web API + React TanStack Table

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-10.0.12-green)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TanStack Table](https://img.shields.io/badge/%F0%9F%93%8A-TanStack%20Table%20v9-red)
![Arch](https://img.shields.io/badge/%F0%9F%8F%97-Clean%20Architecture-orange)

> Учебный проект **футбольной лиги**: ASP.NET Core Web API (игроки + команды) и React-клиент с таблицей на **TanStack Table v9**. Название репозитория говорит само: главный эксперимент здесь — **пагинация** (плюс сортировка и фильтрация) — всё на стороне клиента.

База — известный туториал [sunmeat/aspnetcore_tanstack_table_sorting](https://github.com/sunmeat/aspnetcore_tanstack_table_sorting): слои переименованы в Clean Architecture, а в React-клиент добавлены пагинация и фильтрация колонок.

---

## 🏗️ Архитектура (кликабельно)

| Слой | Содержимое | Что оно несёт |
|---|---|---|
| [Soccer.Domain](aspnetcore_tanstack_table_sorting-master/Soccer.Domain/) | Сущности + контракты | [Player.cs](aspnetcore_tanstack_table_sorting-master/Soccer.Domain/Entities/Player.cs) (`Id, Name, Age, Position, TeamId`) и [Team.cs](aspnetcore_tanstack_table_sorting-master/Soccer.Domain/Entities/Team.cs) (`Id, Name, Coach, Players`) с навигацией 1:M; `IRepository<T>` и `IUnitOfWork` — ядро без зависимостей |
| [Soccer.Infrastructure](aspnetcore_tanstack_table_sorting-master/Soccer.Infrastructure/) | EF Core + репозитории | [SoccerContext.cs](aspnetcore_tanstack_table_sorting-master/Soccer.Infrastructure/Persistence/SoccerContext.cs) — уникальные индексы по `Name` и **HasData-сидинг: 15 команд и 26 реальных футболистов**; [PlayerRepository](aspnetcore_tanstack_table_sorting-master/Soccer.Infrastructure/Repositories/PlayerRepository.cs), [EFUnitOfWork.cs](aspnetcore_tanstack_table_sorting-master/Soccer.Infrastructure/Repositories/EFUnitOfWork.cs); DI через `AddDbContext + UseSqlServer` (LocalDB) |
| [Soccer.Application](aspnetcore_tanstack_table_sorting-master/Soccer.Application/) | Сервисы + DTO | [PlayerService.cs](aspnetcore_tanstack_table_sorting-master/Soccer.Application/Services/PlayerService.cs) / TeamService на контракте `IEntityService<DTO>`; [PlayerDTO](aspnetcore_tanstack_table_sorting-master/Soccer.Application/DTO/PlayerDTO.cs) с именем команды строкой; [MappingProfile.cs](aspnetcore_tanstack_table_sorting-master/Soccer.Application/Mapping/MappingProfile.cs) — AutoMapper 16 |
| [Soccer.Common](aspnetcore_tanstack_table_sorting-master/Soccer.Common/) | Общее | Единственный житель — `ValidationException` |
| [Soccer.WebAPI](aspnetcore_tanstack_table_sorting-master/Soccer.WebAPI/) | Presentation | [PlayersController.cs](aspnetcore_tanstack_table_sorting-master/Soccer.WebAPI/Controllers/PlayersController.cs) и [TeamsController.cs](aspnetcore_tanstack_table_sorting-master/Soccer.WebAPI/Controllers/TeamsController.cs): `GET/POST/PUT/DELETE` по `api/players` и `api/teams`; [Program.cs](aspnetcore_tanstack_table_sorting-master/Soccer.WebAPI/Program.cs) — композиционный корень `AddInfrastructure() + AddApplication()` |
| [react.client](aspnetcore_tanstack_table_sorting-master/react.client/) | SPA на Vite | Вся магия таблицы — в [src/App.jsx](aspnetcore_tanstack_table_sorting-master/react.client/src/App.jsx) (~620 строк): вкладки «Гравці»/«Команди», CRUD-формы, модалка удаления |

## 📊 Пагинация, сортировка, фильтрация — как это работает

Всё живёт в [App.jsx](aspnetcore_tanstack_table_sorting-master/react.client/src/App.jsx) через **v9 alpha API** TanStack (`tableFeatures({...})` вместо v8-шного `useReactTable` + `getCoreRowModel`):

| Фича | Как реализовано |
|---|---|
| 🔢 **Пагинация** | `rowPaginationFeature` + `createPaginatedRowModel()`; состояние `useState({ pageIndex: 0, pageSize: 5 })`; кнопки «первая/назад/вперёд/последняя» через `setPageIndex / previousPage / nextPage / getPageCount`. Рендерится только на вкладке игроков |
| ↕️ **Сортировка** | `rowSortingFeature` + `createSortedRowModel()`; клик по заголовку → `getToggleSortingHandler()`, стрелки ▲/▼ по `getIsSorted()` |
| 🔍 **Фильтрация** (бонус) | `columnFilteringFeature` + `createFilteredRowModel` + `filterFn_includesString` — поиск подстроки по колонкам. В README туториала её нет, это местное дополнение |
| 🧹 **Reset** | При переключении вкладки pageIndex сбрасывается в 0 |

**Важно: пагинация чисто клиентская.** На бэкенде нет ни `Skip/Take`, ни `PaginationParams`, ни `IQueryable` наружу — контроллеры отдают весь список сразу (`GetAll() → ToListAsync()`), а режет его уже TanStack. Для 26 футболистов это норм, для 26 000 — уже нет 🙂

## 🧯 Заметки из практики

- **README внутри проекта отстал от кода**: описывает только сортировку, а footer приложения честно пишет «сортировка + пагінація + фільтрація». Название репо (`Pagination`) — про ту часть, которую туториал не документирует.
- **`Database.EnsureCreated()` в конструкторе DbContext** — на каждый чих создаёт БД; учебный компромисс вместо миграций.
- **`PUT /api/players/{id}` игнорирует id из маршрута** — обновление идёт по `Id` из тела запроса.
- **Двойной маппинг**: AutoMapper настроен и работает в `GetAll()`, но `Create/Update/Get` маппят вручную.
- **`.sln` ссылается на `React.Client\`, а папка называется `react.client`** — на Linux/CI путь сломается (case-sensitive).
- **Таблица команд без наворотов** — рендерится сырым `teams.map()`, все фичи только у игроков.
- **Seed-ID с пропусками** (2, 3, 5 … 1014, 1200) — наследство от исходного туториала.
- Репозитории возвращают материализованные списки (`ToListAsync()`), поэтому server-side пагинацию не прикрутить без переписывания слоя данных на `IQueryable`.

## 🗺️ Куда всё выросло

```
[DB] EF Core Database First → здесь: Clean Architecture + Generic Repository + Unit of Work
[DB] WebSocket-чат на Fly.io → здесь: REST CRUD с DI-слоями
[CSharp] уроки LINQ → здесь: AutoMapper + DTO-проекции
TanStack Table v9 → следующий шаг: server-side пагинация (Skip/Take + page/pageSize)
```

## 🔗 Соседние репозитории

| Репозиторий | Связь |
|---|---|
| [DB](https://github.com/ZemNyux/DB) | EF Core Database First и Dapper — здесь тот же EF, но уже с чистой архитектурой |
| [CSharp](https://github.com/ZemNyux/CSharp) | Курс ООП C#: классы, LINQ, делегаты — фундамент этого API |
| [ReactProject](https://github.com/ZemNyux/ReactProject) | City Morgue shop на React 18 + Redux Toolkit — другой подход к фронту, без таблиц |
| [FavoriteFilmsWebAPI](https://github.com/ZemNyux/FavoriteFilmsWebAPI) | Ещё один ASP.NET Core Web API — CRUD по фильмам |
