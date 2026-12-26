<img src="assets/aurora.webp" width="100%" alt="Евгений Федотов, PHP Backend Developer">

<p align="center">
  <a href="https://t.me/teagamesen"><img src="assets/telegram.svg" alt="Telegram"></a>
  <a href="https://career.habr.com/warlikelaux"><img src="assets/habr.svg" alt="Хабр Карьера"></a>
  <a href="https://github.com/WarLikeLaux?tab=repositories"><img src="assets/repos.svg" alt="Все репозитории"></a>
</p>

В IT с **2018 года**, коммерческой разработкой занимаюсь с **2020-го**. Начинал в техподдержке, параллельно администрировал серверы, а затем в той же компании перешёл в разработку.

Пишу бэкенд на **PHP, Yii2 и Laravel**. Разрабатывал интернет-магазины для бизнеса и частных клиентов, а также PIM-систему. Сейчас в [Телетайпе](https://teletype.app/) развиваю публичный API и интеграции с мессенджерами и CRM.

Особое внимание уделяю архитектуре приложений, производительности и автоматизированному тестированию. С помощью AI-агентов разбираю инциденты, а для параллельной работы над задачами разработал [Pitbox](https://github.com/WarLikeLaux/pitbox).

## <img src="assets/merge.svg" width="23" align="absmiddle" alt=""> Open Source

### [Yii2 Framework](https://github.com/yiisoft/yii2)

В основной репозиторий Yii2 приняли **[29 моих PR](https://github.com/yiisoft/yii2/pulls?q=is%3Apr+is%3Amerged+author%3AWarLikeLaux)**. Исправил [загрузку связанных записей в ActiveRecord](https://github.com/yiisoft/yii2/pull/20893) и [обработку подзапросов с `findBySql()`](https://github.com/yiisoft/yii2/pull/20902), добавил [тесты для AssetManager](https://github.com/yiisoft/yii2/pull/20789) и [дополнил русскую документацию](https://github.com/yiisoft/yii2/pull/20769).

### [Teletype App](https://github.com/Teletype-App)

- **[VK PHP SDK](https://github.com/Teletype-App/vk-php-sdk)**. Обновил форк официального SDK, исправил ошибки в OAuth и устранил проблемы совместимости с PHP 8.
- **[Teletype MCP Server](https://github.com/Teletype-App/teletype-mcp-server)**. Доработал и подготовил к публикации MCP-сервер на TypeScript для работы AI-агентов с публичным API Телетайпа.

## <img src="assets/projects.svg" width="23" align="absmiddle" alt=""> Личные проекты

| Проект | Описание |
| :--- | :--- |
| **[Yii2 Book Catalog](https://github.com/WarLikeLaux/yii2-book-catalog)** | Пример чистой архитектуры на PHP 8.5 и Yii2 с DDD, CQS и доменными событиями. В проекте больше 1000 тестов, а их качество я проверяю с помощью Infection. |
| **[Yii2 SaaS Sandbox](https://github.com/WarLikeLaux/yii2-saas-sandbox)** | Стенд для проверки отказоустойчивости приложений на Yii2. На примерах с PostgreSQL, RabbitMQ и Redis показываю, как работают Transactional Outbox, Circuit Breaker и Rate Limiting. |
| **[HAPI](https://github.com/WarLikeLaux/hapi)** | Развиваю свой форк платформы для управления AI-агентами. Добавил координацию нескольких агентов и возможность проводить ревью кода с телефона. |
| **[Pitbox](https://github.com/WarLikeLaux/pitbox)** | Написал CLI и MCP-сервер для параллельной работы над одним проектом. Pitbox выделяет каждому агенту отдельный Git worktree и возвращает его в пул после слияния изменений. |
| **[Phew](https://github.com/WarLikeLaux/phew)** | Написал на Rust форматтер для шаблонов, в которых HTML соседствует с PHP и виджетами Yii2. Реализовал собственный лексер и парсер, который строит AST. |

## <img src="assets/stack.svg" width="23" align="absmiddle" alt=""> Технологический стек

<table>
  <tr><th align="left" width="180">Направление</th><th align="left" width="700">Технологии</th></tr>
  <tr><td><strong>Backend</strong></td><td><code>PHP 8</code> <code>Yii2</code> <code>Laravel</code> <code>Python</code> <code>TypeScript</code> <code>Node.js</code> <code>Rust</code></td></tr>
  <tr><td><strong>Базы данных и поиск</strong></td><td><code>PostgreSQL</code> <code>MySQL</code> <code>Elasticsearch</code> <code>Sphinx</code></td></tr>
  <tr><td><strong>Кэш и очереди</strong></td><td><code>Redis</code> <code>RabbitMQ</code></td></tr>
  <tr><td><strong>API и интеграции</strong></td><td><code>REST API</code> <code>WebSocket</code> <code>Webhooks</code> <code>MCP</code></td></tr>
  <tr><td><strong>Frontend</strong></td><td><code>Vue 3</code> <code>JavaScript</code> <code>TypeScript</code> <code>jQuery</code> <code>HTMX</code></td></tr>
  <tr><td><strong>Тестирование</strong></td><td><code>PHPUnit</code> <code>Codeception</code> <code>Infection</code></td></tr>
  <tr><td><strong>Качество кода</strong></td><td><code>PHPStan</code> <code>Psalm</code> <code>Mago</code> <code>Rector</code> <code>PHP_CodeSniffer</code></td></tr>
  <tr><td><strong>Инфраструктура</strong></td><td><code>Linux</code> <code>Nginx</code> <code>Docker</code> <code>GitLab CI/CD</code> <code>S3</code></td></tr>
  <tr><td><strong>Мониторинг</strong></td><td><code>Prometheus</code> <code>Grafana</code> <code>StatsD</code> <code>Zabbix</code> <code>Kibana</code></td></tr>
  <tr><td><strong>AI-инструменты</strong></td><td><code>Codex</code> <code>Claude Code</code> <code>Cursor</code> <code>Google AI Studio</code></td></tr>
</table>
