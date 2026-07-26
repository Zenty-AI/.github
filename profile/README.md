# lune

Инструменты дизайн-аудита интерфейсов на локальных языковых моделях.
Design review tooling powered by locally hosted language models.

---

## Русский

lune — набор инструментов для дизайнеров, работающих в Figma. Основной продукт — плагин, который проводит структурный разбор выбранного фрейма и позволяет обсудить результат в диалоге с моделью.

### Как это работает

Дизайнер выбирает фрейм, определяет **личность** — роль, от лица которой оценивается макет, — и **контекст** — продукт, его аудиторию и ограничения. Плагин передаёт модели структуру фрейма, его изображение и обе карточки, после чего возвращает разбор по схеме «гипотеза — доказательство — решение — следующий шаг».

### Подход

| Принцип | Что это означает |
| --- | --- |
| Локальная обработка | Анализ выполняется через Ollama на машине пользователя; макеты не передаются во внешние сервисы. |
| Работа без учётных записей | Регистрация, авторизация и серверное хранение данных не используются. Настройки хранятся в локальном хранилище Figma. |
| Настраиваемая оптика | Один и тот же экран можно оценить с позиций разных ролей и продуктовых ограничений. |
| Многоязычность | Интерфейс и ответы модели доступны на русском, английском и сербском языках. |
| Практический результат | Вместо балльной оценки — перечень правок с обоснованием и предложенным следующим шагом. |

### Репозиторий

| Репозиторий | Назначение |
| --- | --- |
| [LuneHelper](https://github.com/Zenty-AI/LuneHelper) | Плагин для Figma: выбор фрейма, управление личностями и контекстами, анализ и обсуждение |

---

## English

lune is a set of tools for designers working in Figma. The core product is a plugin that performs a structured review of a selected frame and lets the designer discuss the result with the model.

### How it works

The designer selects a frame and defines a **person** — the role the design is evaluated from — and a **context** — the product, its audience and its constraints. The plugin sends the frame structure, its rendered image and both cards to the model, which returns a review structured as hypothesis, evidence, solution and next step.

### Approach

| Principle | What it means |
| --- | --- |
| Local processing | Analysis runs through Ollama on the user's machine; designs are never sent to third-party services. |
| No accounts | No registration, authentication or server-side storage. Settings live in Figma's local storage. |
| Configurable perspective | The same screen can be evaluated from different roles and product constraints. |
| Multilingual | Interface and model responses are available in Russian, English and Serbian. |
| Actionable output | Instead of a numeric score, a list of changes with reasoning and a proposed next step. |

### Repository

| Repository | Purpose |
| --- | --- |
| [LuneHelper](https://github.com/Zenty-AI/LuneHelper) | Figma plugin: frame selection, person and context management, analysis and discussion |

---

Контакты · Contact: [GitHub](https://github.com/sharyzadizain) · [Telegram](https://t.me/KabanovMakap)
