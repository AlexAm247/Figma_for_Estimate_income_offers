# Пошаговая инструкция: Figma + Claude Code Design System

## Обзор

Эта инструкция описывает, как создать **бренд-бук** (дизайн-систему) в Figma,
экспортировать его в код через дизайн-токены, и использовать во всех ваших проектах
через Claude Code.

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Figma     │────>│  Design Tokens   │────>│  CSS / Tailwind  │
│  (дизайн)   │     │  (.tokens.json)  │     │  / React / etc.  │
└─────────────┘     └──────────────────┘     └─────────────────┘
       ^                     ^                        │
       │                     │                        │
       │              Style Dictionary                │
       │              (трансформация)                  │
       │                                              v
       └──────── Figma MCP Server ◄──────── Claude Code
```

---

## Шаг 1: Подключить Figma MCP Server к Claude Code

MCP Server позволяет Claude Code напрямую читать ваши макеты из Figma.

### Вариант A: Удалённый сервер (рекомендуется)

```bash
claude mcp add --transport http figma-remote-mcp https://mcp.figma.com/mcp
```

Для глобальной настройки (все проекты):

```bash
claude mcp add --transport http --scope user figma-remote-mcp https://mcp.figma.com/mcp
```

### Вариант B: Локальный сервер через Figma Desktop

1. Откройте **Figma Desktop** → Настройки
2. Включите **"Dev Mode MCP Server"** (запустится на `http://127.0.0.1:3845/sse`)
3. Подключите:

```bash
claude mcp add --transport sse figma-dev-mode-mcp-server http://127.0.0.1:3845/sse
```

### Вариант C: Community MCP (бесплатный, без Dev Mode лицензии)

```bash
git clone https://github.com/arinspunk/claude-talk-to-figma-mcp
cd claude-talk-to-figma-mcp
npm install && npm run build
```

Затем добавьте в `.claude/settings.json`:

```json
{
  "mcpServers": {
    "figma-community": {
      "command": "node",
      "args": ["path/to/claude-talk-to-figma-mcp/dist/index.js"]
    }
  }
}
```

> **Примечание:** Официальный MCP требует **Dev Mode лицензию**. Starter план
> ограничен ~6 вызовами/месяц.

---

## Шаг 2: Создать файл дизайн-системы в Figma

### 2.1 Создайте новый файл в Figma

Назовите его: **"Brand — Estimate Income Offers"**

### 2.2 Структура страниц

Создайте следующие страницы в файле:

| Страница | Содержимое |
|----------|-----------|
| **Cover** | Обложка с названием системы и версией |
| **Colors** | Все цветовые стили (palette + semantic) |
| **Typography** | Шрифты, размеры, стили текста |
| **Spacing & Grid** | Сетка 4px, отступы, радиусы |
| **Buttons** | Все варианты кнопок (primary, secondary, ghost, danger) × (sm, md, lg) |
| **Inputs** | Текстовые поля, селекты, состояния |
| **Filters** | Фильтр-чипы, теги, переключатели |
| **Cards** | Карточки, контейнеры |
| **Income Badges** | Бейджи для позитивного/негативного дохода |
| **Icons** | Набор иконок |
| **Patterns** | Готовые паттерны: таблицы, формы, дашборды |

### 2.3 Создайте Figma Variables

В Figma откройте панель **Variables** и создайте коллекции:

1. **Colors** — импортируйте значения из `design-system/tokens/colors.tokens.json`
2. **Typography** — размеры шрифтов, веса
3. **Spacing** — все отступы (4, 8, 12, 16, 20, 24, 32...)
4. **Radius** — радиусы скругления

> **Совет:** Используйте плагин **Tokens Studio** для импорта JSON-токенов
> напрямую в Figma Variables.

---

## Шаг 3: Настроить дизайн-токены (Design Tokens)

Токены — это единый источник правды между Figma и кодом.

### 3.1 Структура файлов токенов

```
design-system/
  tokens/
    colors.tokens.json       ← Цвета (палитра + семантические)
    typography.tokens.json   ← Типографика
    spacing.tokens.json      ← Отступы, радиусы, тени
    components.tokens.json   ← Токены компонентов (кнопки, инпуты, фильтры)
```

Все файлы уже созданы в этом репозитории в формате **W3C DTCG 2025.10** —
это стабильный индустриальный стандарт.

### 3.2 Формат W3C DTCG

```json
{
  "color": {
    "$type": "color",
    "primary": {
      "$value": "#3399FF",
      "$description": "Primary brand color"
    }
  }
}
```

Ключевые правила:
- Все мета-свойства начинаются с `$` (`$value`, `$type`, `$description`)
- Ссылки используют фигурные скобки: `"{color.palette.blue.500}"`
- Расширение файлов: `.tokens.json`

---

## Шаг 4: Импортировать токены в Figma через Tokens Studio

### 4.1 Установите плагин Tokens Studio

1. Откройте Figma → **Plugins** → найдите **"Tokens Studio"**
2. Установите плагин

### 4.2 Подключите токены из репозитория

1. Откройте Tokens Studio → **Settings** → **Sync providers**
2. Выберите **GitHub** (или **GitLab** / **JSON**)
3. Укажите:
   - **Repository:** `AlexAm247/Figma_for_Estimate_income_offers`
   - **Branch:** `claude/figma-design-system-jSWSV`
   - **File path:** `design-system/tokens/`
   - **Token format:** `W3C DTCG`
4. Нажмите **Pull from GitHub**

Теперь токены из кода автоматически синхронизируются с Figma.

### 4.3 Примените токены к Figma Variables

В Tokens Studio нажмите **"Create Variables"** — все токены станут
нативными Figma Variables, которые можно применять к фреймам и компонентам.

---

## Шаг 5: Создать компоненты в Figma

### 5.1 Кнопки (Buttons)

Создайте компонент с вариантами:

```
Button
├── Variant: type = primary | secondary | danger | ghost
├── Variant: size = sm | md | lg
├── Variant: state = default | hover | active | disabled
└── Variant: icon = none | left | right | only
```

Привяжите цвета к Figma Variables:
- Fill → `color/semantic/primary`
- Text → `color/semantic/text-inverse`
- Corner radius → `radius/md`
- Padding → `spacing/4` (horizontal), `spacing/2` (vertical)

### 5.2 Фильтры (Filter Chips)

```
FilterChip
├── Variant: state = default | active
├── Variant: hasIcon = true | false
└── Variant: removable = true | false
```

- Background default → `color/palette/gray/100`
- Background active → `color/semantic/primary-light`
- Text active → `color/semantic/primary`
- Border radius → `radius/full` (pill shape)

### 5.3 Карточки дохода (Income Cards)

```
IncomeCard
├── Variant: trend = positive | negative | neutral
└── Slot: content
```

- Positive badge: зелёный фон + зелёный текст
- Negative badge: красный фон + красный текст

---

## Шаг 6: Трансформировать токены в код (Style Dictionary)

### 6.1 Установите Style Dictionary

```bash
npm install style-dictionary --save-dev
```

### 6.2 Конфигурация

Файл `design-system/build/style-dictionary.config.json` уже создан в этом
репозитории. Он генерирует:

- **CSS Custom Properties** (`--color-primary: #3399FF`)
- **SCSS Variables** (`$color-primary: #3399FF`)
- **JavaScript/TypeScript** объект с токенами
- **Tailwind Config** расширение

### 6.3 Запустите сборку

```bash
npx style-dictionary build --config design-system/build/style-dictionary.config.json
```

Результат появится в `design-system/build/output/`.

---

## Шаг 7: Использовать дизайн-систему в Claude Code

### 7.1 Добавьте CLAUDE.md в каждый проект

Создайте файл `CLAUDE.md` в корне проекта (уже создан в этом репозитории):

```markdown
## Design System

This project uses the design system from:
- Repository: AlexAm247/Figma_for_Estimate_income_offers
- Figma file: [Brand — Estimate Income Offers](YOUR_FIGMA_LINK)

### How to use:
1. Import design tokens from `design-system/tokens/`
2. Use semantic color names, not raw hex values
3. Follow spacing scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80
4. Use Inter font for UI, JetBrains Mono for numbers
```

### 7.2 Как Claude Code будет использовать это

Когда вы работаете с Claude Code в любом проекте:

1. **Скопируйте папку `design-system/tokens/`** в новый проект
2. Claude Code прочитает CLAUDE.md и токены
3. При написании кода он будет использовать правильные цвета, отступы и стили
4. Через Figma MCP Server он сможет сверяться с макетами

### 7.3 Пример запроса к Claude Code

```
Создай форму с фильтрами для дохода по датам.
Используй дизайн-систему из design-system/tokens/.
Цвета бери из semantic tokens. Стиль кнопок — primary, md.
```

---

## Шаг 8: Синхронизация Figma ↔ Код

### Двусторонний workflow

```
  Дизайнер                             Разработчик
     │                                      │
     │  1. Меняет цвет в Figma              │
     │  2. Tokens Studio → Push to Git      │
     │─────────────────────────────────────>│
     │                                      │  3. Pull токены
     │                                      │  4. style-dictionary build
     │                                      │  5. CSS обновляется автоматически
     │                                      │
     │  6. Разработчик добавляет            │
     │     новый компонент                  │
     │<─────────────────────────────────────│
     │  7. Tokens Studio → Pull from Git    │
     │  8. Новые токены появляются в Figma  │
```

### Автоматизация через CI/CD

Добавьте в `.github/workflows/tokens.yml`:

```yaml
name: Build Design Tokens
on:
  push:
    paths: ['design-system/tokens/**']

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx style-dictionary build --config design-system/build/style-dictionary.config.json
      - uses: actions/upload-artifact@v4
        with:
          name: design-tokens-output
          path: design-system/build/output/
```

---

## Шаг 9: Переиспользование в других проектах

### Вариант A: Git Submodule (рекомендуется)

```bash
# В новом проекте:
git submodule add https://github.com/AlexAm247/Figma_for_Estimate_income_offers.git design-system-source

# Ссылка на токены:
ln -s design-system-source/design-system/tokens tokens
```

### Вариант B: npm-пакет

1. Опубликуйте токены как npm-пакет:

```bash
cd design-system
npm init -y --name @alexam247/design-tokens
npm publish
```

2. В других проектах:

```bash
npm install @alexam247/design-tokens
```

3. Импорт:

```javascript
import tokens from '@alexam247/design-tokens/tokens/colors.tokens.json';
```

### Вариант C: Простое копирование

```bash
# Скопировать папку tokens в новый проект
cp -r design-system/tokens/ ~/my-new-project/design-tokens/
```

---

## Шаг 10: Чек-лист готовности

- [ ] Figma MCP Server подключён к Claude Code
- [ ] Файл дизайн-системы создан в Figma
- [ ] Variables созданы в Figma (цвета, типографика, отступы)
- [ ] Компоненты в Figma (кнопки, инпуты, фильтры, карточки)
- [ ] Токены в формате W3C DTCG в репозитории
- [ ] Tokens Studio подключён к GitHub
- [ ] Style Dictionary настроен и генерирует CSS/SCSS
- [ ] CLAUDE.md описывает дизайн-систему
- [ ] CI/CD пайплайн для автосборки токенов
- [ ] Другие проекты подключены через submodule/npm/copy

---

## Полезные ссылки

| Ресурс | URL |
|--------|-----|
| W3C Design Tokens Spec | https://www.designtokens.org/tr/drafts/format/ |
| Tokens Studio Docs | https://docs.tokens.studio |
| Style Dictionary | https://styledictionary.com |
| Figma MCP Server | https://help.figma.com/hc/en-us/articles/32132100833559 |
| Figma Variables API | https://developers.figma.com/docs/rest-api/variables/ |
| Figma Code Connect | https://www.figma.com/blog/introducing-code-connect/ |
