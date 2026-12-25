# Awesome AI Tools (RU)

Подборка инструментов для кодинг-агентов, AI-автоматизации и локального ИИ. У каждого пункта — короткое описание, официальная ссылка и, где есть, подробный разбор на русском.

[Fulcrum Labs](https://fulcrumlabs.ru/) · [Telegram](https://t.me/ai_neural_net) · [Все разборы](https://fulcrumlabs.ru/blog/)

> Список живой: присылайте PR с новыми инструментами. Без партнёрских ссылок и рекламы.

## Содержание

- [Кодинг-агенты](#coding-agents)
- [Скилы и плагины](#skills)
- [Оркестрация](#orchestration)
- [MCP и данные](#mcp)
- [Локальный ИИ](#local-ai)
- [Обучение](#learning)
- [Видео и контент](#video)

---

## Кодинг-агенты

### Claude Code

Терминальный кодинг-агент Anthropic. Читает проект, правит файлы, запускает команды и подключает MCP; работает в терминале и IDE, хорошо тянет длинные задачи.

[Официальный сайт](https://www.anthropic.com/claude-code) · [Подробный разбор](https://fulcrumlabs.ru/blog/claude-code-polnyj-gid-po-ustanovke-i-ispolzovaniyu-ii-pomoshnika-dlya-programmistov-v-rossii/)

### OpenAI Codex CLI

CLI-агент OpenAI для работы с репозиторием. Правит код, запускает команды в песочнице, спрашивает подтверждения и поддерживает MCP; работает с ChatGPT-планом или API-ключом.

[Официальный сайт](https://github.com/openai/codex) · [Подробный разбор](https://fulcrumlabs.ru/blog/codex-cli-ai-agent-ot-openai-dlya-razrabotchikov/)

### Gemini CLI

Бесплатный CLI-агент Google с открытым кодом. Даёт большой контекст, умеет читать файлы, запускать команды и подключать MCP; хорош для вайб-кодинга и разбора проектов.

[Официальный сайт](https://github.com/google-gemini/gemini-cli) · [Подробный разбор](https://fulcrumlabs.ru/blog/besplatnyj-gemini-25-pro-v-cli-luchshij-ii-dlya-vajbkodinga/)

### Qwen Code

Открытый CLI-агент Alibaba на моделях Qwen. Форк Gemini CLI с щедрым бесплатным лимитом, поддержкой инструментов и MCP; вариант для работы без оплаты.

[Официальный сайт](https://github.com/QwenLM/qwen-code) · [Подробный разбор](https://fulcrumlabs.ru/blog/besplatnyj-qwen-code-ai-agent-s-otkrytym-kodom-dlya-razrabotchikov-podrobnyj-obzor/)

### Kilo Code

Открытый AI-агент для VS Code и JetBrains. Есть режимы планирования, кода и отладки, marketplace MCP и поддержка сотен моделей; подходит для повседневной разработки.

[Официальный сайт](https://kilocode.ai) · [Подробный разбор](https://fulcrumlabs.ru/blog/kilo-code-obzor-open-source-ai-agenta-dlya-vs-code-i-jetbrains/)

### Cursor

AI-редактор кода с агентом и автодополнением. Видит контекст репозитория, умеет вносить правки по описанию и работать в фоне; платный, но есть пробный период.

[Официальный сайт](https://cursor.com)

### Windsurf

AI-IDE с агентом Cascade. Понимает проект целиком, предлагает правки и выполняет многошаговые задачи; ориентирован на потоковую работу без переключения вкладок.

[Официальный сайт](https://windsurf.com)

### Cline

Открытый агент для VS Code. Работает в режимах планирования и действия, запускает терминал, ходит в браузер и подключает MCP; можно использовать свои API-ключи.

[Официальный сайт](https://cline.bot)

### Roo Code

Форк Cline с настраиваемыми режимами и ролями. Позволяет разделять планирование, код, ревью и отладку, подключать MCP и свои модели; гибкий вариант для тех, кому мало Cline.

[Официальный сайт](https://roocode.com)

### Aider

Терминальный парный программист. Правит файлы по запросу, делает git-коммиты, строит карту репозитория и умеет запускать тесты; минималистичный workflow без IDE.

[Официальный сайт](https://aider.chat)

### Continue

Открытый AI-ассистент для IDE. Подключает локальные и облачные модели, кастомные правила и контекст; хорош для тех, кто хочет свой ассистент внутри VS Code или JetBrains.

[Официальный сайт](https://continue.dev)

### GitHub Copilot

Ассистент GitHub для автодополнения, чата и агентного режима. Умеет объяснять код, генерировать тесты и ревьюить пул-реквесты; работает в популярных IDE и на github.com.

[Официальный сайт](https://github.com/features/copilot)

### JetBrains Junie

AI-агент JetBrains для планирования и выполнения задач в IDE. Разбирает задачу, предлагает план и вносит правки; интегрирован в экосистему JetBrains.

[Официальный сайт](https://www.jetbrains.com/junie/)

### Oh My Pi (omp)

Терминальный AI-агент для кодинга с акцентом на тулинг. Показывает высокие бенчмарки за счёт LSP, DAP, субагентов и управления контекстом; нишевый, но мощный инструмент.

[Подробный разбор](https://fulcrumlabs.ru/blog/oh-my-pi-omp-polnyy-obzor-i-gayd-po-terminalnomu-ai-agentu-dlya-kodinga/)

### SmolAgents

Лёгкий конструктор AI-агентов на Python от Hugging Face. Агент пишет и исполняет код вместо JSON-схем, подключает инструменты и работает с локальными моделями через Ollama.

[Официальный сайт](https://github.com/huggingface/smolagents) · [Подробный разбор](https://fulcrumlabs.ru/blog/smolagents-praktichnyy-konstruktor-ai-agentov-na-python-ot-hugging-face/)

## Скилы и плагины

### Superpowers

Набор скилов для кодинг-агентов. Задаёт цикл «спецификация → план → тесты → ревью», работает в Claude Code, Codex, Cursor и других средах; полезен для дисциплины разработки.

[Официальный сайт](https://github.com/obra/superpowers) · [Подробный разбор](https://fulcrumlabs.ru/blog/superpowers-polnyy-obzor-i-prakticheskiy-gayd-po-naboru-skilov-dlya-koding-agentov/)

### ECC

Библиотека из 68 субагентов и 293 скилов для кодинг-агентов. Есть роли planner, tdd-guide, code-reviewer и готовые правила; ставится в Claude Code, Codex и Cursor.

[Официальный сайт](https://github.com/affaan-m/ecc) · [Подробный разбор](https://fulcrumlabs.ru/blog/ecc-obzor-i-gayd-po-naboru-iz-68-subagentov-i-293-skilov-dlya-koding-agentov/)

### mattpocock/skills

Открытая библиотека Agent Skills от Мэтта Покока. Скилы для TDD, декомпозиции задач, уточнения требований и код-ревью субагентами; хороший пример аккуратных рабочих инструкций.

[Официальный сайт](https://github.com/mattpocock/skills) · [Подробный разбор](https://fulcrumlabs.ru/blog/mattpocockskills-obzor-i-gayd-po-naboru-agent-skills-dlya-koding-agentov/)

### Taste Skill

Скил для сборки сайтов без шаблонного дизайна. Учитывает тип бизнеса, подбирает палитру и шрифты, собирает по одной сетке и проверяет вёрстку в браузере.

[Официальный сайт](https://github.com/Leonxlnx/taste-skill) · [Подробный разбор](https://fulcrumlabs.ru/blog/taste-skill-obzor-i-prakticheskiy-gayd-po-skilu-kotoryy-sobiraet-sayty-bez-shablonnogo-vida/)

### UI UX Pro Max

Скил для дизайна интерфейсов. Даёт агенту каталог стилей, палитр и отраслевых правил, чтобы тот выбирал решения под продукт, а не рисовал одинаковые карточки.

[Подробный разбор](https://fulcrumlabs.ru/blog/ui-ux-pro-max-kak-nauchit-koding-agenta-sobirat-interfeysy-a-ne-serye-kartochki/)

### SkillSpector

Сканер скилов AI-агентов до установки. Ищет опасные паттерны, считает риск 0–100, умеет работать в CI и блокировать установку через MCP-гейт.

[Подробный разбор](https://fulcrumlabs.ru/blog/skillspector-proverka-skilov-ai-agentov-do-ustanovki/)

### Skill Recorder

Записывает действия на экране и превращает их в скил или автоматизацию. Разбирает запись через GitHub Copilot и собирает инструкцию для агентов Microsoft.

[Подробный разбор](https://fulcrumlabs.ru/blog/skill-recorder-odna-zapis-ekrana-i-skil-dlya-agenta-gotov/)

### gstack

Набор скилов для проверки кода агента до прода. Добавляет четыре роли: разбор идеи, ревью диффа, проверка в браузере и выпуск с отчётом; снижает риск слепого коммита.

[Подробный разбор](https://fulcrumlabs.ru/blog/gstack-proverka-koda-agenta-do-proda-obzor-i-prakticheskiy-gayd/)

### Caveman

Инструмент для экономии токенов. Сжимает логи, JSON, YAML и страницы до отправки в модель, заставляет агента отвечать короче; есть замеры и ограничения.

[Подробный разбор](https://fulcrumlabs.ru/blog/caveman-kak-tratit-menshe-tokenov-na-agenta-razbor-mehaniki-i-zamerov/)

### billion-context

Прокси для сжатия истории кодинг-агента. Превращает отработанную часть диалога в конспекты, возвращает детали по запросу и позволяет вести одну сессию днями.

[Подробный разбор](https://fulcrumlabs.ru/blog/billion-context-szhatie-istorii-koding-agenta-dlinnye-sessii-i-ekonomiya-tokenov-obzor-i-gayd/)

## Оркестрация

### oh-my-claudecode

Мультиагентная оркестрация для Claude Code. 19 специализированных субагентов, командный пайплайн в пять фаз и воркеры в tmux; экономит токены и разгружает основной контекст.

[Подробный разбор](https://fulcrumlabs.ru/blog/oh-my-claudecode-polnyy-obzor-i-prakticheskiy-gayd-po-multiagentnoy-orkestratsii-v-claude-code/)

### Orca

Среда для параллельных AI-агентов в Git Worktrees. Изолирует задачи, поддерживает несколько аккаунтов, Design Mode и мобильный контроль; удобна для флота агентов.

[Подробный разбор](https://fulcrumlabs.ru/blog/orca-polnyy-obzor-i-prakticheskiy-gayd-po-orkestratsii-parallelnyh-ai-agentov-v-git-worktrees/)

### Orchestrator.inc

Десктопное приложение для управления командой кодинг-агентов. Доска задач, изоляция работы, контроль пул-реквестов, встроенный браузер и ответы с телефона.

[Официальный сайт](https://orchestrator.inc) · [Подробный разбор](https://fulcrumlabs.ru/blog/orchestratorinc-obzor-i-gayd-po-upravleniyu-komandoy-koding-agentov/)

### Paperclip

Открытая платформа для автономной компании из AI-агентов. Таск-менеджер, оргструктура, бюджеты, шлюзы согласования и адаптеры под Claude Code, Codex, OpenClaw.

[Официальный сайт](https://github.com/paperclipai/paperclip) · [Подробный разбор](https://fulcrumlabs.ru/blog/paperclip-polnyy-obzor-i-prakticheskiy-gayd-po-upravleniyu-avtonomnoy-kompaniey-iz-ai-agentov/)

### Autopilot

Фреймворк и агентский скил для автономной разработки. Четыре режима, изоляция контекста субагентов, манифест требований, слепая приёмка и живой дашборд.

[Подробный разбор](https://fulcrumlabs.ru/blog/autopilot-polnyy-obzor-i-prakticheskiy-gayd-po-avtonomnoy-razrabotke-proektov-dlya-ai-agentov/)

### crewAI

Фреймворк для команд автономных агентов. Агенты получают роли, цели и инструменты, работают через tasks и processes; подходит для совместного решения задач.

[Официальный сайт](https://github.com/crewAIInc/crewAI) · [Подробный разбор](https://fulcrumlabs.ru/blog/orkestratsiya-avtonomnyh-agentov-s-crewai-freymvork-dlya-sovmestnogo-intellekta/)

### AutoGPT

Один из первых автономных агентов. Ставит цели, разбивает их на шаги, использует инструменты и память; сейчас развивается как платформа для агентных сценариев.

[Официальный сайт](https://github.com/Significant-Gravitas/AutoGPT) · [Подробный разбор](https://fulcrumlabs.ru/blog/kak-razvernut-i-ispolzovat-autogpt-dlya-avtomatizatsii-zadach-s-avtonomnymi-iiagentami/)

### OpenAI Agents SDK

SDK для агентов с инструментами, передачей задач и guardrails. Поддерживает сессии, трассировку и MCP; минимальный слой поверх моделей OpenAI.

[Официальный сайт](https://github.com/openai/openai-agents-python) · [Подробный разбор](https://fulcrumlabs.ru/blog/openai-agents-sdk-sozdanie-mcp-agentov-dlya-raboty-s-realnymi-prilozheniyami/)

### LangChain

Фреймворк для LLM-приложений. Даёт цепочки, инструменты, память, RAG и интеграции с десятками сервисов; база для многих агентных проектов.

[Официальный сайт](https://github.com/langchain-ai/langchain) · [Подробный разбор](https://fulcrumlabs.ru/blog/kak-ispolzovat-langchain-dlya-nadyozhnyh-aiagentov-arhitektura-primery-i-gayd/)

### LangGraph

Графы состояний для агентов и долгих процессов. Поддерживает циклы, ветвления, персистентность и участие человека; удобен для сложных многоагентных workflow.

[Официальный сайт](https://github.com/langchain-ai/langgraph)

### AutoGen

Фреймворк Microsoft для мультиагентных диалогов. Агенты общаются, вызывают код и инструменты, работают в группе; хорош для исследований и прототипов.

[Официальный сайт](https://github.com/microsoft/autogen)

### MetaGPT

Мультиагентная команда, которая пишет код по описанию. Внутри роли продакт-менеджера, архитектора и инженера, а также стандартные операционные процедуры.

[Официальный сайт](https://github.com/geekan/MetaGPT)

### n8n

Визуальная автоматизация с AI-узлами. 400+ интеграций, self-host или облако, поддержка агентов и LLM; удобна для связки сервисов без кода.

[Официальный сайт](https://n8n.io) · [Подробный разбор](https://fulcrumlabs.ru/blog/vizualnaya-avtomatizatsiya-rabochih-protsessov-s-n8n-platforma-s-native-ai-i-400-integratsiyami/)

### Dify

Платформа для agentic workflow и LLM-приложений. Есть RAG, управление моделями, API и визуальный конструктор; подходит для продакшн-сценариев.

[Официальный сайт](https://dify.ai) · [Подробный разбор](https://fulcrumlabs.ru/blog/kak-ispolzovat-dify-dlya-productionready-razrabotki-agentnyh-rabochih-protsessov/)

### Langflow

Визуальный конструктор AI-агентов и потоков. Собирает цепочки из компонентов, тестирует и деплоит как API; хорош для быстрого прототипирования.

[Официальный сайт](https://www.langflow.org) · [Подробный разбор](https://fulcrumlabs.ru/blog/kak-ispolzovat-langflow-dlya-vizualnoy-razrabotki-i-deploya-ai-agentov/)

### Flowise

Low-code конструктор LLM-цепочек и агентов. Визуальные chatflows, работа с векторными базами и инструментами; вариант для тех, кто не хочет писать код.

[Официальный сайт](https://flowiseai.com)

## MCP и данные

### Awesome MCP Servers

Коллекция MCP-серверов для AI-агентов. Собраны официальные и community-реализации по категориям: файлы, базы, браузеры, API и другие инструменты.

[Официальный сайт](https://github.com/punkpeye/awesome-mcp-servers) · [Подробный разбор](https://fulcrumlabs.ru/blog/polnoe-rukovodstvo-po-awesome-mcp-servers-dlya-razrabotchikov-ii/)

### Model Context Protocol

Открытый протокол подключения инструментов и данных к LLM. Описывает tools, resources и prompts, работает по JSON-RPC; стандарт для интеграций агентов.

[Официальный сайт](https://modelcontextprotocol.io)

### Playwright MCP

MCP-сервер для управления браузером через Playwright. Открывает страницы, кликает, заполняет формы и читает DOM; полезен для браузерных агентов и тестов.

[Официальный сайт](https://github.com/microsoft/playwright-mcp)

### Context7

MCP-сервер с актуальной документацией библиотек. Отдаёт версионированные доки и примеры кода, чтобы агент не выдумывал устаревшие API.

[Официальный сайт](https://github.com/upstash/context7)

### Chrome DevTools MCP

MCP для Chrome DevTools. Даёт агенту доступ к консоли, сети, производительности и скриншотам; помогает отлаживать веб-приложения прямо из чата.

[Официальный сайт](https://github.com/ChromeDevTools/chrome-devtools-mcp)

### Agentation

Визуальная разметка UI для кодинг-агентов. Клик по элементу, точные DOM-селекторы и передача контекста в Claude Code или Codex через MCP.

[Подробный разбор](https://fulcrumlabs.ru/blog/agentation-polnyy-obzor-i-prakticheskiy-gayd-po-vizualnomu-fidbeku-dlya-ai-agentov-cherez-mcp/)

### REA

MCP-сервер для реверс-инжиниринга приложений. Разбирает бинарники, Electron и нативный код через Ghidra и Hopper; подключается к кодинг-агентам.

[Подробный разбор](https://fulcrumlabs.ru/blog/rea-polnyy-obzor-i-prakticheskiy-gayd-po-revers-inzhiniringu-prilozheniy-cherez-mcp-dlya-ai-agentov/)

### Archify

Скил для построения интерактивных схем кода. Превращает идею или репозиторий в архитектуру, sequence-диаграммы и рабочий процесс агента; умеет экспортировать.

[Подробный разбор](https://fulcrumlabs.ru/blog/archify-interaktivnye-shemy-koda-pryamo-iz-chata-s-koding-agentom-obzor-i-gayd/)

### Graphify

Строит локальный граф зависимостей проекта. Даёт агенту карту кодовой базы без сторонних баз и лишнего расхода токенов; полезен для больших репозиториев.

[Подробный разбор](https://fulcrumlabs.ru/blog/graphify-polnyy-obzor-i-prakticheskiy-gayd-po-grafam-znaniy-kodovoy-bazy-dlya-ai-agentov/)

### Scrapling

Адаптивный веб-скрейпинг для RAG и LLM. Обходит Cloudflare Turnstile, переживает изменения вёрстки, есть спайдеры и MCP-сервер; подходит для сбора данных.

[Официальный сайт](https://github.com/D4Vinci/Scrapling) · [Подробный разбор](https://fulcrumlabs.ru/blog/scrapling-polnyy-obzor-i-prakticheskiy-gayd-po-adaptivnomu-veb-skreypingu-i-podgotovke-dannyh-dlya-llm/)

### Mem0

Слой долговременной памяти для AI-агентов. Извлекает факты из диалога, хранит их и подмешивает в контекст через гибридный поиск; есть Python-клиент и бенчмарки.

[Официальный сайт](https://github.com/mem0ai/mem0) · [Подробный разбор](https://fulcrumlabs.ru/blog/mem0-polnyy-obzor-i-prakticheskiy-gayd-po-nastroyke-dolgovremennoy-pamyati-dlya-ai-agentov/)

### Snyk Agent Scan

Аудит безопасности AI-агентов, MCP и скилов. Ищет prompt-инъекции, проверяет серверы и Agent Skills, считает риск и умеет запускаться в CI/CD.

[Подробный разбор](https://fulcrumlabs.ru/blog/snyk-agent-scan-polnyy-obzor-i-prakticheskiy-gayd-po-auditu-bezopasnosti-ai-agentov-mcp-i-skilov/)

### OmniRoute

Локальный AI-шлюз для кодинг-агентов. Единый эндпоинт, стратегии роутинга, автоматический fallback, сжатие контекста и MCP; снижает расходы на модели.

[Подробный разбор](https://fulcrumlabs.ru/blog/omniroute-polnyy-obzor-i-prakticheskiy-gayd-po-nastroyke-edinogo-ai-shlyuza-dlya-koding-agentov/)

## Локальный ИИ

### Ollama

Локальный запуск LLM одной командой. Скачивает модели, поднимает API и работает на CPU или GPU; база для приватных AI-сценариев.

[Официальный сайт](https://ollama.com)

### LM Studio

Десктопный клиент для локальных моделей. Ищет и скачивает LLM, даёт чат и OpenAI-совместимый сервер; удобен для тестов без терминала.

[Официальный сайт](https://lmstudio.ai)

### Open WebUI

Веб-интерфейс для Ollama и OpenAI API. Поддерживает пользователей, RAG, историю и офлайн-работу; ставится локально или в Docker.

[Официальный сайт](https://github.com/open-webui/open-webui) · [Подробный разбор](https://fulcrumlabs.ru/blog/kak-bystro-razvernut-i-ispolzovat-open-webui-dlya-udobnogo-ai-interfeysa/)

### ComfyUI

Графовый GUI и API для diffusion-моделей. Собирает пайплайны из нод, поддерживает custom nodes и автоматизацию генерации изображений.

[Официальный сайт](https://github.com/comfyanonymous/ComfyUI) · [Подробный разбор](https://fulcrumlabs.ru/blog/kak-ispolzovat-comfyui-dlya-modulnoy-vizualnoy-razrabotki-diffusion-modeley/)

### Stable Diffusion WebUI

Веб-интерфейс для Stable Diffusion. txt2img, img2img, inpainting, расширения и оптимизация под GPU; классический инструмент для генерации изображений.

[Официальный сайт](https://github.com/AUTOMATIC1111/stable-diffusion-webui) · [Подробный разбор](https://fulcrumlabs.ru/blog/polnoe-rukovodstvo-po-stable-diffusion-webui-ustanovka-primery-i-optimizatsiya-pod-gpu/)

### NextChat

Лёгкий мультиплатформенный AI-ассистент. Работает в браузере и на десктопе, хранит данные локально, поддерживает промпты, маски и TTS; есть self-host.

[Официальный сайт](https://github.com/ChatGPTNextWeb/NextChat) · [Подробный разбор](https://fulcrumlabs.ru/blog/lyogkiy-multiplatformennyy-aiassistent-nextchat-prakticheskiy-obzor-i-rukovodstvo/)

### chatgpt-on-wechat

Мультимодальный чат-бот для WeChat и корпоративных каналов. Подключает разные LLM, голос, изображения и базу знаний; разворачивается самостоятельно.

[Официальный сайт](https://github.com/zhayujie/chatgpt-on-wechat) · [Подробный разбор](https://fulcrumlabs.ru/blog/chatgpt-on-wechat-postroenie-mnogofunktsionalnogo-chat-bota-dlya-wechat-i-korporativnyh-kanalov/)

### Ray

Платформа распределённых вычислений для ML. Ray Train, Tune и Serve помогают масштабировать обучение и инференс; используется в продакшене.

[Официальный сайт](https://github.com/ray-project/ray) · [Подробный разбор](https://fulcrumlabs.ru/blog/ray-masshtabiruemaya-platforma-dlya-raspredelyonnyh-ai-vychisleniy-i-uskoreniya-ml-rabochih-nagruzok/)

### vLLM

Быстрый inference-сервер для LLM. PagedAttention и непрерывный батчинг дают высокую пропускную способность; есть OpenAI-совместимый API.

[Официальный сайт](https://github.com/vllm-project/vllm)

### OpenRouter

Единый API к сотням моделей. Даёт маршрутизацию, fallback и прозрачные цены; удобен, когда не хочется подключать каждого провайдера отдельно.

[Официальный сайт](https://openrouter.ai)

### Perplexity

Поисковая нейросеть с ответами и источниками. Умеет искать в вебе, сравнивать модели и работать с файлами; есть бесплатный и Pro-режимы.

[Официальный сайт](https://perplexity.ai) · [Подробный разбор](https://fulcrumlabs.ru/blog/perplexity-ai-za-500r-na-god-polnyj-gajd-po-ispolzovaniyu-i-oplate-v-2025-godu/)

### GigaChat

Российская модель Сбера. Работает с текстом, кодом и изображениями, доступна через чат и API; ориентирована на русский язык и локальный бизнес.

[Официальный сайт](https://giga.chat) · [Подробный разбор](https://fulcrumlabs.ru/blog/rossijskie-nejroseti-gigachat-i-yandexgpt-polnyj-obzor-vozmozhnostej-v-2025-godu/)

### YandexGPT

Российская модель Яндекса. Доступна через API и облачные сервисы, умеет генерировать текст и код; используется в бизнес-задачах и продуктах Яндекса.

[Официальный сайт](https://ya.ru/ai/yandexgpt) · [Подробный разбор](https://fulcrumlabs.ru/blog/rossijskie-nejroseti-gigachat-i-yandexgpt-polnyj-obzor-vozmozhnostej-v-2025-godu/)

### 9RouterX

Локальный self-hosted LLM-шлюз и оптимизатор токенов на Go в одном бинарнике (`127.0.0.1:20128`) для Claude Code, Cursor, Cline и Codex CLI: трансляция OpenAI/Anthropic/Gemini, автоматический failover, обратимое сжатие контекста и 248 бесплатных моделей.

- Сайт: [9routerx.yanstd.dev](https://9routerx.yanstd.dev)
- GitHub: [yanstd888/9routerx](https://github.com/yanstd888/9routerx)

## Обучение

### LLMs-from-scratch

Книга и код по сборке ChatGPT-подобной модели. Токенизация, внимание, обучение и inference на PyTorch; для тех, кто хочет понять LLM изнутри.

[Официальный сайт](https://github.com/rasbt/LLMs-from-scratch) · [Подробный разбор](https://fulcrumlabs.ru/blog/prakticheskoe-rukovodstvo-po-realizatsii-chatgpt-podobnogo-llm-v-pytorch-llms-from-scratch/)

### awesome-llm-apps

Коллекция LLM-приложений, агентов и RAG-примеров. Собраны проекты на OpenAI, Anthropic, Gemini и открытых моделях; удобно для идей и старта.

[Официальный сайт](https://github.com/Shubhamsaboo/awesome-llm-apps) · [Подробный разбор](https://fulcrumlabs.ru/blog/prakticheskiy-putevoditel-po-awesome-llm-apps-kollektsiya-llm-prilozheniy-agentov-i-rag/)

### generative-ai-for-beginners

21 урок по генеративному ИИ от Microsoft. Промпты, RAG, агенты и практические проекты; бесплатный курс для старта.

[Официальный сайт](https://github.com/microsoft/generative-ai-for-beginners) · [Подробный разбор](https://fulcrumlabs.ru/blog/prakticheskoe-rukovodstvo-po-generative-ai-for-beginners-21-urok-dlya-starta-generativnogo-ii/)

### system-prompts-and-models-of-ai-tools

Коллекция системных промптов и моделей популярных AI-инструментов. Позволяет сравнивать поведение и изучать, как устроены ассистенты.

[Официальный сайт](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) · [Подробный разбор](https://fulcrumlabs.ru/blog/glubokiy-obzor-system-prompts-and-models-of-ai-tools-biblioteka-sistemnyh-podskazok-i-modeley-dlya-ai-agentov/)

## Видео и контент

### Remotion

Видео на React. Позволяет собирать и монтировать ролики кодом, рендерить локально или в Lambda; есть Agent Skills для работы через кодинг-агента.

[Официальный сайт](https://github.com/remotion-dev/remotion) · [Подробный разбор](https://fulcrumlabs.ru/blog/remotion-video-s-nulya-i-montazh-cherez-ii-agenta-obzor-i-prakticheskiy-gayd/)

### Runway

Генерация и редактирование видео нейросетью. Text-to-video, image-to-video и инструменты монтажа; один из самых известных видеогенераторов.

[Официальный сайт](https://runwayml.com) · [Подробный разбор](https://fulcrumlabs.ru/blog/luchshie-ai-generatory-video-2025-obzor-7-servisov-s-primerami-raboty/)

### Synthesia

Видео с AI-аватарами и озвучкой. Текст превращается в ролик с говорящим аватаром на десятках языков; используется для обучения и презентаций.

[Официальный сайт](https://synthesia.io) · [Подробный разбор](https://fulcrumlabs.ru/blog/luchshie-ai-generatory-video-2025-obzor-7-servisov-s-primerami-raboty/)

### Pictory

Автоматический монтаж видео из текста. Подбирает фрагменты, добавляет субтитры и озвучку; удобен для контента из статей и сценариев.

[Официальный сайт](https://pictory.ai) · [Подробный разбор](https://fulcrumlabs.ru/blog/luchshie-ai-generatory-video-2025-obzor-7-servisov-s-primerami-raboty/)

### HeyGen

AI-аватары и перевод видео. Генерирует говорящие головы, синхронизирует губы и переводит ролики; популярен для маркетинга и обучения.

[Официальный сайт](https://heygen.com)

### Kling

Генерация видео из текста и изображений. Умеет делать движение камеры и динамичные сцены; один из сильных видеогенераторов.

[Официальный сайт](https://klingai.com)

### ElevenLabs

Синтез речи и клонирование голоса. Много языков, эмоции, дубляж и API; используется для озвучки видео и продуктов.

[Официальный сайт](https://elevenlabs.io)

### Suno

Генерация музыки и песен по описанию. Создаёт вокал, аранжировку и разные стили; подходит для идей, демо и контента.

[Официальный сайт](https://suno.com)

---

## Как добавить инструмент

1. Форкните репозиторий.
2. Добавьте пункт в подходящую категорию: название, 1–2 предложения, официальная ссылка.
3. Если у Fulcrum Labs есть подробный разбор — добавьте ссылку второй.
4. Откройте PR. Инструмент должен быть рабочим и доступным.

## Лицензия

MIT. Список можно свободно использовать и дополнять.
