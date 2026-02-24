# bettingTest — обзор кодовой базы

Небольшое React + TypeScript приложение на кастомном Webpack, которое загружает список игр Pragmatic Play, фильтрует по типу и поиску и отображает карточки с бесконечной подгрузкой видимой части списка.

## Быстрый старт

```bash
npm install
npm start
```

Полезные команды:

- `npm run typecheck` — проверка TypeScript;
- `npm run build:dev` / `npm run build:prod` — сборки;
- `npm run build:mobile` / `npm run build:desktop` — платформенные сборки.

## Структура проекта

- `src/index.tsx` — точка входа, монтирует React-приложение в `#root`.
- `src/components/App` — корневой компонент с `Provider`, `BrowserRouter`, `Suspense`.
- `src/routes` — маршрутизация (`/` и fallback-маршрут).
- `src/pages/Main` — основная страница: header (фильтры/поиск) + content (список игр).
- `src/store` — Redux Toolkit store + RTK Query API + game slice.
- `src/hooks` — typed hooks и `useOnScreen` для infinite scroll.
- `src/widgets/Loading` и `src/shared` — переиспользуемые UI-части/утилиты.
- `config/build` + `webpack.config.ts` — конфигурация сборки.

## Поток данных

1. `Content` вызывает `useGetGamesQuery()` (RTK Query) и получает `data.result`.
2. Данные кладутся в slice через `gameActions.setGames`.
3. В slice поддерживаются `games`, `gameType`, `search`, `filteredGames`.
4. Любое изменение фильтра/поиска пересчитывает `filteredGames` через `filterGames`.
5. `GamesList` рендерит только первые `loaded` элементов; `useOnScreen` увеличивает `loaded` при пересечении sentinel-элемента.

## Что важно знать новичку

- В проекте есть alias `@` → `src` (настроен и в TS, и в Webpack).
- Фильтрация сейчас полностью на клиенте; API запрашивается один раз (`game_list`).
- В `services/action-creators.ts` есть action creators + selectors, но в коде используются и они, и `gameActions` из slice. Это рабочий, но смешанный стиль.
- `useOnScreen` хранит observer в state, но не делает cleanup/disconnect в `useEffect` — стоит учитывать при доработках infinite scroll.
- Error-page сразу редиректит на `/`; это скорее fallback-redirect, чем полноценный экран ошибки.

## Куда смотреть дальше

1. **Store и фильтрация**: `src/store/reducers/game/*` — понять структуру slice и логику фильтра.
2. **UI-слой Main**: `src/pages/Main/ui/*` — где происходят поиск/фильтр и рендер карточек.
3. **Инфраструктура сборки**: `webpack.config.ts`, `config/build/*` — если нужно менять dev/prod-пайплайн.
4. **Типизация и DX**: `src/hooks/useTypedDispatch.ts`, `src/hooks/useTypedSelector.ts`, `tsconfig.json`.

## Идеи для первых улучшений

- Добавить cleanup для `IntersectionObserver` в `useOnScreen`.
- Убрать дублирование action creators (оставить единый стиль через slice actions/selectors).
- Добавить unit-тесты для `filterGames`.
- Сделать нормальную страницу `Error` без мгновенного редиректа.
