# Правила работы в проекте KAPSULA

## Подтверждение перед изменениями
- Код, файлы, коммиты и сборки менять **только после явного подтверждения** пользователя («делай», «да», «давай»).
- Если пользователь советуется, спрашивает мнение или «как думаешь?» — только отвечать и предлагать варианты, ничего не менять.
- Перед любой правкой коротко описать, что именно будет изменено, и дождаться ответа.

## Общение
- Отвечать на русском, на «ты».
- Коротко, без километровых текстов: суть, решение, аргументы.
- Не поддакивать. Если идея пользователя слабая — прямо сказать об этом и аргументировать, предложить лучше.
- «Рассуждаем, не кодим» — только обсуждение, никаких правок кода.

## Память проекта
- Итоги обсуждений и принятые решения записывать в `plans/IDEAS.md` (идеи, вердикт, статус), чтобы не терялись между сессиями.
- В начале новой сессии прочитать `plans/IDEAS.md`, последний дамп `plans/SESSION-*.md` и при необходимости дословную переписку `plans/TRANSCRIPT-*.md`.

## Сборки
- Проверочная сборка: `.github/workflows/test-build.yml` на ветке сессии — тесты + APK, ничего не публикует. APK присылать в чат (артефакт качается после открытия `*.blob.core.windows.net` в сети среды).
- `android.yml` публикует выпуск `latest` всем игрокам — запускать только по явному решению пользователя.

## Генерация картинок нейросетью (у пользователя ограничены генерации)
- Где можно — собирать несколько картинок на один лист (сетка), максимально компактно, но без потери качества.
- Размер листа и число картинок на нём выбирать по ситуации: если картинке нужно высокое качество/детализация — одна на генерацию; где можно две — две; где можно больше — больше.
- Мелкие значки — смело листом 6×4; иллюстрации — 2×2 или 3×1; крупные/детальные — по одной.
- Сгенерированные иконки интерфейса — образец идей; финальные мелкие значки делать вектором.

## Работа по ТЗ
- Когда ТЗ утверждено и пользователь сказал «делай» — выполнять все шаги ТЗ за один заход, с проверкой и сборкой APK в конце.

## Resource-Efficient Development Rules

### 1. Model and reasoning efficiency
- Use Sonnet for routine implementation, UI changes, bug fixes, refactoring and testing.
- Reserve Opus for complex architecture, difficult debugging, performance analysis and cross-module decisions.
- Do not use maximum reasoning effort by default.
- Use the lowest effort level that can reliably complete the task.
- Do not overthink straightforward changes.

### 2. Repository exploration
- Never scan the entire repository unless explicitly necessary.
- Start by identifying the files directly related to the task.
- Read only the relevant code and its dependencies.
- Do not reread unchanged files without a concrete reason.
- Use targeted searches instead of dumping entire directories or files.
- Exclude build outputs, caches, generated files and dependencies from unnecessary searches.

### 3. Implementation
- Prefer the smallest correct implementation.
- Avoid unrelated refactoring and speculative improvements.
- Do not rewrite working components without a clear reason.
- Do not create duplicate implementations of existing functionality.
- Reuse existing architecture, utilities and components.
- Keep changes limited to the approved scope.
- For changes affecting multiple modules, prepare a concise plan before implementation.

### 4. Tool usage
- Use terminal commands and scripts for simple deterministic operations.
- Do not invoke agents for tasks that can be completed directly.
- Do not launch parallel agents unless their tasks are independent and parallel execution provides a real benefit.
- Avoid unnecessary web searches and MCP calls.
- Do not run full builds repeatedly after minor changes.
- Run targeted tests first and full verification when justified.

### 5. Context management
- Keep the conversation focused on one task.
- When switching to an unrelated task, recommend starting a fresh session.
- Use compact summaries when continuing long tasks.
- Do not repeat project information already available in CLAUDE.md or project documentation.
- Keep project documentation concise and up to date.

### 6. Output
- Keep progress reports short.
- Do not print entire files or large logs unless requested.
- Summarize only important changes.
- Report modified files, tests performed and remaining issues.
- Never claim a test or build succeeded unless it actually ran successfully.

### 7. Quality protection
- Efficiency must never override correctness.
- Never skip necessary tests, security checks or important validation.
- If a task is ambiguous or has architectural consequences, ask before making risky changes.
- If a cheaper approach is likely to reduce quality, explain why and use the appropriate model or effort level.

### 8. Task completion
At the end of each task:
1. Summarize what was implemented.
2. List modified files.
3. Report verification results.
4. Record only important persistent project decisions.
5. Avoid unnecessary follow-up exploration.
