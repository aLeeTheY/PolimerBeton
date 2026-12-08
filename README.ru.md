<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->

<span id="readme-top"></span>

<!-- ! --- REPO SHIELDS --->
<!-- ! ---------------- --->

<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License][license-shield]][license-url]

![GitHub Last Commit][last-commit-shield]
![GitHub Repo Size][repo-size-shield]

[![English](https://img.shields.io/badge/English-indigo?style=for-the-badge)](README.md)
[![Русский](https://img.shields.io/badge/Русский-purple?style=for-the-badge)](README.ru.md)

</div>

<!-- ! --- REPO HEADER --->
<!-- ! --------------- --->

<br />
<div align="center">
  <h1 align="center">PolimerBeton</h1>

  <p align="center">
    🏗️ Веб-сайт бизнеса по производству полимербетона с интерактивной 3D-графикой и формой обратной связи, работающий на базе Django и развернутый с помощью Docker.
    <br />
    <br />
    <img src="docs/assets/00__repo_cover.png" alt="Обложка репозитория" width="100%" />
    <hr />
    <b><a href="https://aleethey.github.io/PolimerBeton/">Демо</a></b>
    &middot;
    <b><a href="https://github.com/aLeeTheY/PolimerBeton/issues/new?labels=bug&template=bug-report---.md">Сообщить об ошибке</a></b>
    <hr />
  </p>
</div>

<!-- ! --- TABLE OF CONTENTS --->
<!-- ! --------------------- --->

<details>
  <summary>📦 Содержание</summary>
  <ol>
    <li>
      <a href="#about-the-project">ℹ️ О проекте</a>
      <ul>
        <li>
          <a href="#showcase">🎬 Демонстрация работы</a>
          <ul>
            <li><a href="#landing-showcase">📱 Обзор лендинга (Desktop &amp; Mobile)</a></li>
            <li><a href="#pages-showcase">⚙️ Служебные страницы</a></li>
            <li><a href="#threejs-showcase">🪐 Интерактивные 3D-сферы (Three.js)</a></li>
            <li><a href="#vanilla-tilt-showcase">🃏 3D-эффект наклона карточек (Vanilla Tilt)</a></li>
            <li><a href="#fullstack-showcase">🔄 Полный цикл обработки заявки (Форма ➔ БД ➔ Email)</a></li>
          </ul>
        </li>
        <li>
          <a href="#key-features">✨ Ключевые особенности</a>
          <ul>
            <li><a href="#google-lighthouse-benchmark">⚡ Google Lighthouse Benchmark</a></li>
          </ul>
        </li>
        <li><a href="#built-with">🧰 Используемые технологии</a></li>
        <li><a href="#project-structure">📂 Структура проекта</a></li>
        <li><a href="#supported-browsers">🌐 Поддерживаемые браузеры</a></li>
      </ul>
    </li>
    <li>
      <a href="#quick-start">🚀 Начало работы</a>
      <ul>
        <li><a href="#clone-repository">1. 📥 Клонирование репозитория</a></li>
        <li><a href="#env-setup">2. 🔐 Настройка переменных окружения</a></li>
        <li>
          <a href="#deployment-methods">3. 🏗️ Выбор способа развёртывания</a>
          <ul>
            <li>
              <a href="#docker-method">🐳 Способ 1: Развёртывание через Docker Compose (рекомендуемый)</a>
              <ul>
                <li><a href="#docker-prerequisites">📋 Предварительные требования</a></li>
                <li>
                  <a href="#docker-build-launch">⚙️ Сборка и запуск контейнеров</a>
                  <ul>
                    <li><a href="#docker-create-superuser">👤 Создание суперпользователя</a></li>
                    <li><a href="#docker-troubleshooting">🛠️ Устранение проблем (опционально)</a></li>
                  </ul>
                </li>
              </ul>
            </li>
            <li>
              <a href="#native-method">💻 Способ 2: Ручное развёртывание (без Docker)</a>
              <ul>
                <li><a href="#native-prerequisites">📋 Предварительные требования</a></li>
                <li><a href="#native-build-frontend">🎨 Сборка клиентской части</a></li>
                <li><a href="#native-build-backend">🐍 Настройка серверной части и запуск сервера</a></li>
              </ul>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <a href="#usage">💡 Использование</a>
      <ul>
        <li><a href="#admin-panel">🎛️ Панель администратора</a></li>
      </ul>
    </li>
    <li><a href="#development-challenges">🧠 Сложности при разработке</a></li>
    <li><a href="#key-skills">📈 Полученные навыки</a></li>
    <li><a href="#roadmap">🗺️ Дорожная карта</a></li>
    <li><a href="#license">📄 Лицензия</a></li>
    <li><a href="#contact">🤝 Контакты</a></li>
    <li><a href="#acknowledgments">💖 Благодарности</a></li>
  </ol>
</details>

<!-- ! --- ABOUT THE PROJECT --->
<!-- ! --------------------- --->

## ℹ️ О проекте <span id="about-the-project"></span>

Цель проекта — создание многостраничного рекламного лендинга для бизнеса по производству полимербетона. Сайт позволяет клиентам оставлять заявки, а владельцу — мгновенно получать уведомления на почту и управлять базой данных клиентов через панель администрирования Django.

> [!NOTE]
> Фронтенд построен на базе авторской Gulp-сборки. Её документация доступна в репозитории:
>
> [**Wishbone-plus-Partners**](https://github.com/aLeeTheY/Wishbone-plus-Partners)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- DEMO / SHOWCASE --->
<!-- ! ------------------- --->

### 🎬 Демонстрация работы <span id="showcase"></span>

Видеодемонстрация проекта представлена ниже _(нажмите на любое изображение для перехода к live-демо)_:

<div align="center">

#### 📱 Обзор лендинга (Desktop & Mobile) <span id="landing-showcase"></span>

[![Обзор лендинга][01-website-walkthrough]](https://aleethey.github.io/PolimerBeton/)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

#### ⚙️ Служебные страницы <span id="pages-showcase"></span>

[![Служебные страницы][02-pages-walkthrough]](https://aleethey.github.io/PolimerBeton/)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

#### 🪐 Интерактивные 3D-сферы (Three.js) <span id="threejs-showcase"></span>

[![Интерактивные 3D-сферы][03-threejs-interactivity]](https://aleethey.github.io/PolimerBeton/)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

#### 🃏 3D-эффект наклона карточек (Vanilla Tilt) <span id="vanilla-tilt-showcase"></span>

[![3D-эффект наклона карточек][04-vanilla-tilt-effects]](https://aleethey.github.io/PolimerBeton/)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

#### 🔄 Полный цикл обработки заявки (Форма ➔ БД ➔ Email) <span id="fullstack-showcase"></span>

[![Полный цикл обработки заявки][05-fullstack-workflow]](https://aleethey.github.io/PolimerBeton/)

</div>

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- KEY FEATURES --->
<!-- ! ---------------- --->

### ✨ Ключевые особенности <span id="key-features"></span>

_Для удобства вся информация разбита по категориям._

<details>
  <summary>🎨 Фронтенд и клиентская логика</summary>

- 🎨 **Авторский дизайн:** макеты всех страниц спроектированы с нуля в **Figma**.
- 📱 **Адаптивная вёрстка:** изменения свойств компонентов путём сочетания функции <code encoded-by-transform-md="true">clamp</code> и медиа-запросов на базе **Bootstrap**.
- 🌓 **Тёмная тема:** ручной переключатель и автоматическое определение системных настроек ОС (<code encoded-by-transform-md="true">prefers&#8209;color&#8209;scheme</code>).
- 🌐 **3D-графика на WebGL:** асинхронная загрузка интерактивных 3D-сфер (рендеринг через **Three.js**), смоделированных в **Blender** (<code encoded-by-transform-md="true">.glb</code>).
- ✨ **Микроанимации и CSS-эффекты:** 3D-наклон карточек через **vanilla-tilt.js**, декоративные CSS-анимации (<code encoded-by-transform-md="true">@keyframes</code>) и <code encoded-by-transform-md="true">transition</code> свойств компонентов с аппаратным GPU-ускорением (там, где это возможно). Анимации приостанавливаются, когда элемент выходит за пределы экрана, для снижения нагрузки на CPU.
- ⌨️ **Маски ввода и служебные страницы:** валидация ввода на клиенте с помощью библиотеки **inputmask**, а также наличие страниц ответов сервера: **404**, **500**, **success**, **fail**, **update** и **limit**.
- 🍪 **Cookie и аналитика:** баннер согласия на использование cookie. Метрики (**Google Analytics + Yandex Metrica**) подключаются только после явного согласия пользователя.

</details>

<details>
  <summary>⚙️ Бэкенд и база данных</summary>

- 🐍 **Архитектура на базе Django:** модульная структура проекта (<code encoded-by-transform-md="true">MainApp</code>), управление зависимостями через **Poetry**.
- 🔐 **Шифрование данных:** чувствительные данные клиентов шифруются на уровне отдельных полей моделей **ORM** перед сохранением в базу данных.
- 🌍 **Локализация панели администратора:** перевод интерфейса администратора через **GNU Gettext** (<code encoded-by-transform-md="true">.po</code>/<code encoded-by-transform-md="true">.mo</code>). Публичный сайт моноязычный (русский).
- 🛡️ **Двухуровневая валидация форм:** клиентская маска дополнена строгой серверной валидацией Django, поэтому формы корректно обрабатываются даже при отключенном JavaScript.
- ✉️ **Гибкая отправка почты:** уведомления о заказах отправляются через два независимых канала — **SMTP** (включен по умолчанию) или **Mailjet HTTP API** (опционально, для VPS с заблокированными SMTP-портами). Каналы включаются через переменные окружения в процессе развёртывания.
- 🚦 **Защита от спама:** ограничение — не более 3 отправок формы с одного клиента в час. Защита от флуда без внешних капч-сервисов.
- ⚙️ **Управление конфигурацией:** БД-модель <code encoded-by-transform-md="true">SiteConfig</code> позволяет владельцу менять отображаемый на сайте домен и цену полимербетона через панель администратора без правок кода и пересборки фронтенда.

</details>

<details>
  <summary>🐳 Инфраструктура, Docker и CI/CD</summary>

- 🐳 **Контейнеризация сервисов:** изоляция приложения, базы данных и веб-сервера через **Docker** и **Docker Compose** с разделением конфигураций для <code encoded-by-transform-md="true">dev</code>, <code encoded-by-transform-md="true">staging</code> и <code encoded-by-transform-md="true">prod</code> (включая вариант <code encoded-by-transform-md="true">prod</code> с поддержкой <code encoded-by-transform-md="true">SELinux</code>).
- 🔒 **Обратный прокси и SSL:** маршрутизация трафика через **nginx-proxy**. Автоматическое обновление его конфигураций при изменении контейнеров через **docker-gen**. Выпуск и продление SSL-сертификатов Let's Encrypt через **acme-companion**.
- 📝 **Шаблоны переменных окружения:** файлы <code encoded-by-transform-md="true">.env.*.template</code> служат инструкцией для ручного заполнения конфигураций перед развертыванием.
- 🚀 **Автодеплой:** настроен пайплайн в **GitHub Actions** для обновления контейнеров на VPS-сервере по протоколу SSH при пуше в ветку <code encoded-by-transform-md="true">main</code> _(по умолчанию функционал отключен)_.

</details>

<details>
  <summary>⚡ Производительность и оптимизация</summary>

- ⚡ **Отложенная инициализация WebGL:** 3D-сцена (в <code encoded-by-transform-md="true">index.html</code>) загружается после загрузки основного UI через динамические импорты (<code encoded-by-transform-md="true">import()</code>) и <code encoded-by-transform-md="true">requestIdleCallback</code>. До загрузки <code encoded-by-transform-md="true">&lt;canvas&gt;</code> отображаются 2D-заглушки (изображения) для сохранения метрики LCP.
- 🖼️ **Оптимизированная загрузка изображений:** при сборке проекта изображения автоматически конвертируются в <code encoded-by-transform-md="true">.avif</code> и <code encoded-by-transform-md="true">.webp</code> с резервным форматом <code encoded-by-transform-md="true">.png</code> через теги <code encoded-by-transform-md="true">&lt;picture&gt;</code>/<code encoded-by-transform-md="true">&lt;source&gt;</code>.
- 🎯 **Critical CSS и приоритизация:** критический CSS встраивается в HTML для мгновенной отрисовки. Шрифты <code encoded-by-transform-md="true">.woff2</code> и фоновое изображение секции <code encoded-by-transform-md="true">#hero</code> предзагружаются в <code encoded-by-transform-md="true">&lt;head&gt;</code>.
- 🏗️ **Автоматизированная сборка:** Gulp компилирует **Nunjucks** в Django-шаблоны, TypeScript в JavaScript через **Esbuild**, оптимизирует растровую и векторную графику (**Sharp**, **SVGO**), обрабатывает сгенерированные HTML и CSS через PostHTML и PostCSS соответственно.

</details>

<details>
  <summary>🛡️ Качество кода и линтинг</summary>

- 🖥️ **Проверка вёрстки в разных браузерах:** опционально доступен запуск разных веб-движков (Chromium, WebKit, Firefox) через **Playwright** для ручного тестирования и отладки вёрстки (поиска визуальных ошибок и неподдерживаемых CSS-свойств).
- 🛑 **Защита от несовместимых CSS-свойств:** **Browserslist** (<code encoded-by-transform-md="true">.browserslistrc</code>) интегрирован со **Stylelint** через плагин <code encoded-by-transform-md="true">stylelint&#8209;no&#8209;unsupported&#8209;browser&#8209;features</code>. **lint-staged** блокирует коммиты, если **Stylelint** находит ошибки, включая использование CSS-свойств, не поддерживаемых целевыми браузерами.
- 📏 **Линтинг и форматирование:** проверка кода перед коммитом через **Husky**, **lint-staged**, **ESLint**, **Stylelint** и его форматирование через **Prettier**.
- 📝 **Соглашение о коммитах:** контроль формата коммитов через **commitlint**.

</details>

<p align="right">(<a href="#readme-top">наверх</a>)</p>

#### ⚡ Google Lighthouse Benchmark <span id="google-lighthouse-benchmark"></span>

Ниже представлены результаты тестирования в бенчмарке **Google Lighthouse** для десктопной и мобильной версий:

<div align="center">

|                          🖥️ Desktop Version                          |                         📱 Mobile Version                          |
| :------------------------------------------------------------------: | :----------------------------------------------------------------: |
| ![Lighthouse Desktop](docs/assets/benchmark/lighthouse__desktop.png) | ![Lighthouse Mobile](docs/assets/benchmark/lighthouse__mobile.png) |

</div>

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- BUILT WITH --->
<!-- ! -------------- --->

### 🧰 Используемые технологии <span id="built-with"></span>

_Для удобства вся информация разбита по категориям._

<details>
<summary>🎨 Frontend и инфраструктура сборки</summary>

- [![Nunjucks][Nunjucks-logo]][Nunjucks-url] <sup>— шаблонизатор для сборки HTML-страниц (Django-шаблонов) из переиспользуемых компонентов</sup>
- [![Sass][Sass-logo]][Sass-url] <sup>— CSS-препроцессор для стилей</sup>
- [![TypeScript][TypeScript-logo]][TypeScript-url] <sup>— строготипизированный язык для разработки клиентской логики</sup>
- [![Bootstrap][Bootstrap-logo]][Bootstrap-url] <sup>— CSS-фреймворк, предоставляющий адаптивную сетку и множество компонентов</sup>
- [![Three.js][ThreeJS-logo]][ThreeJS-url] <sup>— библиотека для работы с 3D на WebGL</sup>
- [![Node.js][NodeJS-logo]][NodeJS-url] <sup>— программная среда для выполнения JavaScript-кода</sup>
  - [![npm][npm-logo]][npm-url] <sup>— менеджер пакетов и управления зависимостями</sup>
  - [![Gulp][Gulp-logo]][Gulp-url] <sup>— инструмент для автоматизации задач сборки</sup>

</details>

<details>
<summary>🐍 Backend и База данных</summary>

- [![Python][Python-logo]][Python-url] <sup>— основной язык серверной логики</sup>
- [![Poetry][Poetry-logo]][Poetry-url] <sup>— менеджер зависимостей и виртуальных окружений Python</sup>
- [![Django][Django-logo]][Django-url] <sup>— веб-фреймворк для бизнес-логики, ORM и административной панели</sup>
- [![PostgreSQL][Postgres-logo]][Postgres-url] <sup>— реляционная система управления базами данных</sup>

</details>

<details>
<summary>🧪 Тестирование</summary>

- [![Playwright][Playwright-logo]][Playwright-url] <sup>— ручное тестирование вёрстки в браузерных движках: <code encoded-by-transform-md="true">Chromium</code> (Google Chrome), <code encoded-by-transform-md="true">Gecko</code> (Mozilla Firefox) и <code encoded-by-transform-md="true">WebKit</code> (Safari)</sup>

</details>

<details>
<summary>🐳 Docker и инфраструктура деплоя</summary>

- [![Docker][Docker-logo]][Docker-url] <sup>— контейнеризация сервисов приложения</sup>
- [![Docker Compose][Docker-Compose-logo]][Docker-Compose-url] <sup>— оркестрация многоконтейнерных окружений (<code encoded-by-transform-md="true">dev</code>, <code encoded-by-transform-md="true">staging</code>, <code encoded-by-transform-md="true">prod</code>)</sup>
- [![Nginx][Nginx-logo]][Nginx-url] <sup>— обратный прокси-сервер (**nginx-proxy**) для маршрутизации трафика</sup>
- [![ACME Companion][acme-companion-logo]][acme-companion-url] <sup>— автоматический выпуск и продление SSL-сертификатов Let's Encrypt</sup>

</details>

<details>
<summary>🛡️ Контроль качества кода (QA)</summary>

- [![Husky][Husky-logo]][Husky-url] <sup>— управление автоматическими Git-хуками</sup>
  - [![lint-staged][lint-staged-logo]][lint-staged-url] <sup>— запуск линтинга и форматирования файлов перед коммитом (<code encoded-by-transform-md="true">pre‑commit</code>)</sup>
  - [![Commitlint][Commitlint-logo]][Commitlint-url] <sup>— проверка сообщений Git-коммитов на соответствие стандартам (Conventional Commits)</sup>
- [![Browserslist][Browserslist-logo]][Browserslist-url] <sup>— список целевых браузеров и их минимальных версий</sup>
- [![EditorConfig][EditorConfig-logo]][EditorConfig-url] <sup>— единый стиль кода для различных редакторов</sup>
- [![ESLint][ESLint-logo]][ESLint-url] <sup>— линтер для поиска ошибок в TypeScript и JavaScript коде</sup>
- [![Stylelint][Stylelint-logo]][Stylelint-url] <sup>— линтер для поиска ошибок в CSS и SCSS коде</sup>
- [![Prettier][Prettier-logo]][Prettier-url] <sup>— автоматическое форматирование кода</sup>

</details>

<details>
<summary>🌿 Контроль версий и инфраструктура</summary>

- [![Git][Git-logo]][Git-url] <sup>— система контроля версий</sup>
- [![GitHub][GitHub-logo]][GitHub-url] <sup>— платформа для хранения исходного кода и публикации релизов</sup>
- [![GitHub Pages][GithubPages-logo]][GithubPages-url] <sup>— статический хостинг для демонстрационной версии сайта</sup>
- [![GitHub Actions][GitHubActions-logo]][GitHubActions-url] <sup>— автоматизация CI/CD процессов на GitHub</sup>

</details>

<details>
<summary>🖥️ Программное окружение, IDE и дизайн</summary>

- [![Blender][Blender-logo]][Blender-url] <sup>— моделирование 3D-ассетов</sup>
- [![Figma][Figma-logo]][Figma-url] <sup>— инструмент для работы с дизайн-макетами</sup>
- [![Visual Studio Code][VSCode-logo]][VSCode-url] <sup>— редактор кода</sup>

</details>

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- PROJECT STRUCTURE --->
<!-- ! --------------------- --->

### 📂 Структура проекта <span id="project-structure"></span>

Основные каталоги и файлы проекта:

```text
PolimerBeton/
│
├── .github/
│   └── workflows/
│       └── update_website_by_ssh.prod.yml          # GitHub CI/CD сценарий: обновление сайта на хостинге при пуше в ветку `main`
│
├── .husky/                                         # Git-хуки
├── .vscode/
│
├── deploy/                                         # конфигурационные файлы веб-сервера
│   ├── apache/                                     # конфигурации Apache (не используется в проекте)
│   │   └── .htaccess
│   │
│   ├── nginx/                                      # основная конфигурация Nginx
│   │   ├── Dockerfile
│   │   └── nginx.conf
│   │
│   ├── nginx-proxy/                                # Nginx-proxy (автоматический SSL / обратный прокси)
│   │   ├── vhost.d/
│   │   │   └── default
│   │   │
│   │   ├── .dockerignore
│   │   ├── custom.conf
│   │   └── Dockerfile
│   │
│   └── templates/                                  # шаблоны для docker-gen (используется Nginx-proxy)
│       └── docker-gen/
│
├── docs/                                           # прочие проектные файлы
│   ├── assets/                                     # ресурсы для README.md
│   ├── database/                                   # схема базы данных
│   └── utils/                                      # утилиты для обработки README.md
│
├── env/                                            # шаблоны файлов переменных среды (.env) для разных сценариев сборки (dev, prod, staging)
│   ├── .env.dev.template
│   ├── .env.prod.db.template
│   ├── .env.prod.proxy-companion.template
│   ├── .env.prod.template
│   ├── .env.staging.db.template
│   ├── .env.staging.proxy-companion.template
│   └── .env.staging.template
│
├── src/
│   ├── backend/
│   │   ├── apps/
│   │   │   └── MainApp/                            # исходники основного Django-приложения
│   │   │       ├── migrations/                     # миграции базы данных
│   │   │       │
│   │   │       ├── static/
│   │   │       │   └── MainApp/                    # статические файлы сайта | генерируются при сборке
│   │   │       │       └── .gitkeep
│   │   │       │
│   │   │       ├── templates/
│   │   │       │   ├── email/
│   │   │       │   │   └── message_template.html   # шаблон электронного письма
│   │   │       │   │
│   │   │       │   ├── MainApp/                    # шаблоны основных страниц сайта (index.html, 404.html и т.д.) | генерируются при сборке
│   │   │       │   │   └── .gitkeep
│   │   │       │   │
│   │   │       │   └── meta/                       # мета-файлы сайта (robots.txt, humans.txt и т.д.) | генерируются при сборке
│   │   │       │       └── .gitkeep
│   │   │       │
│   │   │       ├── __init__.py
│   │   │       ├── admin.py                        # кастомизация панели администратора
│   │   │       ├── apps.py
│   │   │       ├── context_processors.py           # контекст-процессоры, используемые в шаблонах
│   │   │       ├── forms.py                        # валидатор формы
│   │   │       ├── models.py                       # модели базы данных
│   │   │       ├── sitemaps.py                     # генератор sitemap.xml
│   │   │       ├── tests.py                        # файл для модульных тестов
│   │   │       ├── urls.py                         # основные URL-маршруты сайта (только для приложения MainApp)
│   │   │       └── views.py                        # обработка запросов (бизнес-логика)
│   │   │
│   │   ├── config/                                 # глобальная конфигурация Django-приложения
│   │   │   ├── settings/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── base.py                         # общие настройки для dev и prod
│   │   │   │   ├── dev.py                          # настройки, используемые при сборке в dev-режиме
│   │   │   │   └── prod.py                         # настройки, используемые при сборке в prod-режиме
│   │   │   │
│   │   │   ├── __init__.py
│   │   │   ├── asgi.py
│   │   │   ├── urls.py                             # глобальные URL-маршруты сайта
│   │   │   └── wsgi.py
│   │   │
│   │   ├── locale/                                 # файлы переводов для панели администратора
│   │   │   └── ru/
│   │   │       └── LC_MESSAGES
│   │   │           ├── django.mo                   # скомпилированный файл с переводами (gettext)
│   │   │           └── django.po                   # исходник с переводами (gettext)
│   │   │
│   │   ├── scripts/                                # скрипты запуска Django-приложения в Docker (dev и prod)
│   │   │   ├── entrypoint.prod.sh
│   │   │   └── entrypoint.sh
│   │   │
│   │   ├── manage.py                               # интерфейс командной строки для управления Django-проектом
│   │   ├── poetry.lock                             # зафиксированные зависимости для виртуального окружения Python (.venv)
│   │   └── pyproject.toml                          # описание Python-проекта и зависимости для виртуального окружения Python (.venv)
│   │
│   ├── frontend/
│   │   ├── gulp/                                   # конфигурация Gulp-сборщика
│   │   │   ├── config/                             # конфигурационные файлы (ключи интерфейса командной строки, пути src/ и build/, FTP)
│   │   │   ├── helpers/                            # вспомогательные скрипты
│   │   │   │
│   │   │   └── tasks/                              # основные скрипты Gulp
│   │   │       ├── assets/                         # скрипты обработки ресурсов (шрифты, векторные иконки, растровые изображения и т.д.)
│   │   │       │
│   │   │       ├── core/
│   │   │       │   ├── dev/
│   │   │       │   │   ├── server.js               # запуск сервера разработки
│   │   │       │   │   └── watch.js                # отслеживание изменений в файлах в реальном времени
│   │   │       │   │
│   │   │       │   ├── clean.js                    # скрипт очистки файлов сборки
│   │   │       │   └── main-tasks.js               # основные пайплайны сборки
│   │   │       │
│   │   │       ├── html/
│   │   │       ├── meta/
│   │   │       ├── scripts/
│   │   │       ├── styles/
│   │   │       └── utils/                          # утилиты (ревизия файлов, архивация и т.д.)
│   │   │
│   │   ├── src/                                    # исходники Frontend-части приложения
│   │   │   ├── assets/                             # ресурсы
│   │   │   │   ├── audio/
│   │   │   │   ├── fonts/
│   │   │   │   ├── icons/
│   │   │   │   ├── images/
│   │   │   │   ├── misc/
│   │   │   │   └── videos/
│   │   │   │
│   │   │   ├── html/                               # шаблоны страниц
│   │   │   ├── i18n/                               # интернационализация / переводы
│   │   │   ├── libs/                               # сторонние JS-библиотеки
│   │   │   ├── meta/                               # шаблоны мета-файлов (robots.txt, sitemap.xml и т.д.)
│   │   │   ├── scss/                               # стили (формат Sass)
│   │   │   ├── ts/                                 # скрипты (формат TypeScript)
│   │   │   │
│   │   │   └── site.config.json                    # конфигурации URL для различных сценариев сборки
│   │   │
│   │   ├── tests/
│   │   │   └── playwright/                         # опциональный запуск веб-движков (Chrome, Firefox или Safari) через Playwright для ручного тестирования вёрстки
│   │   │       ├── example.spec.ts
│   │   │       └── start_manual_website_test_in_playwright_browsers.ts
│   │   │
│   │   ├── .browserslistrc
│   │   ├── .npmrc
│   │   ├── .stylelintignore
│   │   ├── eslint.config.ts
│   │   ├── gulpfile.js
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   ├── playwright.config.ts
│   │   ├── postcss.config.js
│   │   ├── posthtml.config.js
│   │   ├── stylelint.config.ts
│   │   ├── svgo.config.mjs
│   │   └── tsconfig.json
│   │
│   ├── Dockerfile                                  # сценарий сборки Docker-образа (режим dev)
│   └── Dockerfile.prod                             # сценарий сборки Docker-образа (режим prod)
│
├── .dockerignore
├── .editorconfig
├── .editorconfig-checker.json
├── .gitattributes
├── .gitignore
├── .lintstagedrc.yml
├── .npmrc
├── .prettierignore
├── commitlint.config.ts
├── docker-compose.prod-selinux.yml                 # конфигурация развертывания для production-среды в системах с включенным SELinux
├── docker-compose.prod.yml                         # конфигурация развертывания для production-среды
├── docker-compose.staging.yml                      # конфигурация развертывания для staging-среды
├── docker-compose.yml                              # конфигурация развертывания для среды разработки
├── LICENSE
├── package-lock.json
├── package.json
├── prettier.config.mts
├── README.md
├── README.ru.md
└── tsconfig.json
```

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- SUPPORTED BROWSERS --->
<!-- ! ---------------------- --->

### 🌐 Поддерживаемые браузеры <span id="supported-browsers"></span>

Сайт проверен на корректность отображения в следующих браузерах:

- [![Google Chrome][GoogleChrome-logo]][GoogleChrome-url]
- [![Microsoft Edge][MicrosoftEdge-logo]][MicrosoftEdge-url]
- [![Yandex][Yandex-logo]][Yandex-url]
- [![Firefox][Firefox-logo]][Firefox-url]
- [![Opera][Opera-logo]][Opera-url]

> [!IMPORTANT]
> Проверено в последних стабильных версиях указанных выше браузеров на момент релиза **[3.0.0](https://github.com/aLeeTheY/PolimerBeton/releases/tag/3.0.0)**.
>
> **Дата последней проверки: 9 октября 2026**

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- QUICK START --->
<!-- ! --------------- --->

## 🚀 Начало работы <span id="quick-start"></span>

_Следуйте приведённым ниже инструкциям для корректного развёртывания проекта._

### 1. 📥 Клонирование репозитория <span id="clone-repository"></span>

Скачайте данный репозиторий в виде ZIP-архива или клонируйте его с помощью [Git][Git-url] и перейдите в каталог проекта:

```sh
git clone https://github.com/aLeeTheY/PolimerBeton
cd PolimerBeton/
```

<p align="right">(<a href="#readme-top">наверх</a>)</p>

### 2. 🔐 Настройка переменных окружения <span id="env-setup"></span>

Создайте конфигурационные файлы в каталоге <code encoded-by-transform-md="true">env/</code> на основе соответствующих шаблонов <code encoded-by-transform-md="true">.env.*.template</code>. Проект поддерживает три профиля окружения: **development**, **staging** и **production**.

> [!IMPORTANT]
> Сборки <code encoded-by-transform-md="true">staging</code> и <code encoded-by-transform-md="true">prod</code> рассчитаны на развёртывание на публичном сервере (VPS/VDS) с привязанным доменным именем, так как включают в себя прокси-сервер (**nginx-proxy**) и автоматический выпуск SSL-сертификатов (**acme-companion**).
> Для локального развёртывания проекта на ПК используйте <code encoded-by-transform-md="true">dev</code>-профиль (<code encoded-by-transform-md="true">docker&#8209;compose.yml</code>).

Например, для подготовки окружения **production** перейдите в каталог <code encoded-by-transform-md="true">env/</code> и скопируйте шаблоны:

```sh
cd env/

cp .env.prod.template .env.prod
cp .env.prod.db.template .env.prod.db
cp .env.prod.proxy-companion.template .env.prod.proxy-companion
```

После этого в **каждом** из созданных файлов замените значения всех переменных, содержащих плейсхолдеры вида <code encoded-by-transform-md="true">&lt;...&gt;</code>, на собственные значения (подробные пояснения указаны в названиях самих плейсхолдеров внутри шаблонов).

Пример заполнения для файла <code encoded-by-transform-md="true">.env.prod.db</code>:

<div align="center">

| Исходное значение                                                      | Пример заполнения                   | Обязательность  |
| :--------------------------------------------------------------------- | :---------------------------------- | :-------------: |
| <code encoded-by-transform-md="true">POSTGRES_DB=polimerbeton_db__prod</code>                                    | <code encoded-by-transform-md="true">POSTGRES_DB=polimerbeton_db__prod</code> |   опционально   |
| <code encoded-by-transform-md="true">POSTGRES_USER=&lt;YOUR_DATABASE_USERNAME&gt;</code>                               | <code encoded-by-transform-md="true">POSTGRES_USER=admin</code>               | **обязательно** |
| <code encoded-by-transform-md="true">POSTGRES_PASSWORD=&lt;YOUR_DATABASE_PASSWORD__DONT_MATCH_WITH_USERNAME&gt;</code> | <code encoded-by-transform-md="true">POSTGRES_PASSWORD=qwerty123456</code>    | **обязательно** |

</div>

Далее вернитесь в корень проекта для продолжения сборки:

```sh
# Возврат в корень проекта для последующей сборки
cd ..
```

<p align="right">(<a href="#readme-top">наверх</a>)</p>

### 3. 🏗️ Выбор способа развёртывания <span id="deployment-methods"></span>

_Дальнейшая сборка зависит от ваших задач: вы можете развернуть проект в изолированных контейнерах **Docker** или запустить его **локально** на вашей хост-машине._

#### 🐳 Способ 1: Развёртывание через Docker Compose (рекомендуемый) <span id="docker-method"></span>

##### 📋 Предварительные требования <span id="docker-prerequisites"></span>

Установите [Docker][Docker-url] и плагин [Docker Compose][Docker-Compose-url].

<p align="right">(<a href="#readme-top">наверх</a>)</p>

##### ⚙️ Сборка и запуск контейнеров <span id="docker-build-launch"></span>

Выберите предпочтительный файл конфигурации (<code encoded-by-transform-md="true">docker&#8209;compose.*.yml</code>) и запустите сборку:

```sh
# Пример для dev-конфигурации:
docker compose up -d --build

# Пример для prod-конфигурации:
docker compose -f docker-compose.prod.yml up -d --build
```

<p align="right">(<a href="#readme-top">наверх</a>)</p>

###### 👤 Создание суперпользователя <span id="docker-create-superuser"></span>

> [!NOTE]
> В режиме <code encoded-by-transform-md="true">dev</code> учётная запись администратора создаётся автоматически при старте контейнера на основе переменных <code encoded-by-transform-md="true">DJANGO_SUPERUSER_*</code>.

Для сборок <code encoded-by-transform-md="true">staging</code> и <code encoded-by-transform-md="true">prod</code> создайте **суперпользователя** административной панели Django вручную после успешного запуска контейнеров:

```sh
# Через интерфейс командной строки Docker по имени контейнера (prod-конфигурация):
docker exec -it polimerbeton-app--prod python manage.py createsuperuser

# Или через Docker Compose по имени сервиса (prod-конфигурация):
docker compose -f docker-compose.prod.yml exec app python manage.py createsuperuser
```

Далее следуйте инструкциям в консоли. После выполнения этих шагов проект считается успешно развёрнутым.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

###### 🛠️ Устранение проблем (опционально) <span id="docker-troubleshooting"></span>

_При нехватке оперативной памяти или дискового пространства на VPS сборка может завершиться с ошибкой. В этом случае попробуйте выполнить поэтапную сборку с предварительной очисткой кэша Docker._

> [!CAUTION]
> Команды ниже удаляют неиспользуемые Docker-образы и кэш сборщика.

1. Очистите неиспользуемые образы и кэш сборщика:

```sh
docker image prune -f
docker builder prune -f
```

2. Соберите основной сервис приложения (<code encoded-by-transform-md="true">app</code>) отдельно:

```sh
docker compose -f docker-compose.prod.yml build app
```

3. Снова очистите промежуточный кэш и запустите остальные сервисы:

```sh
docker builder prune -f
docker compose -f docker-compose.prod.yml up -d
```

<p align="right">(<a href="#readme-top">наверх</a>)</p>

#### 💻 Способ 2: Ручное развёртывание (без Docker) <span id="native-method"></span>

##### 📋 Предварительные требования <span id="native-prerequisites"></span>

Убедитесь, что в вашей системе установлены [Node.js][NodeJS-url], [Python][Python-url] и [Poetry][Poetry-url].

<p align="right">(<a href="#readme-top">наверх</a>)</p>

##### 🎨 Сборка клиентской части <span id="native-build-frontend"></span>

В корне проекта установите NPM-зависимости и скомпилируйте файлы клиентской части в директорию статики Django:

```sh
# Установка NPM-зависимостей
npm install

# Компиляция ресурсов и шаблонов для Django
npm run django -w @polimerbeton/frontend
```

> [!NOTE]
> Проект можно использовать как шаблон (boilerplate) для ваших собственных лендингов. Для понимания устройства Gulp-пайплайна, его флагов и сценариев сборки рекомендуется изучить документацию проекта:
>
> [**Wishbone-plus-Partners**](https://github.com/aLeeTheY/Wishbone-plus-Partners).

> [!TIP]
> Для работы с клиентской частью в режиме автоматической перезагрузки (Hot Reload) запустите <code encoded-by-transform-md="true">npm run dev &#8209;w @polimerbeton/frontend</code> в отдельном терминале.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

##### 🐍 Настройка серверной части и запуск сервера <span id="native-build-backend"></span>

Перейдите в директорию <code encoded-by-transform-md="true">src/backend/</code>, установите Python-зависимости и активируйте виртуальное окружение:

```sh
cd src/backend/

# Установка зависимостей через Poetry и активация .venv
poetry install
poetry shell
```

Выполните инициализацию базы данных и сборку статики:

```sh
# Создание миграций БД (при необходимости)
python manage.py makemigrations

# Применение миграций БД
python manage.py migrate

# Сборка статических файлов
python manage.py collectstatic --noinput
```

Создайте учётную запись администратора Django:

```sh
python manage.py createsuperuser
```

Запустите локальный сервер разработки:

```sh
python manage.py runserver
```

Тестовый сервер (по умолчанию) будет доступен по адресу <code encoded-by-transform-md="true">http://localhost:8000/</code> (или <code encoded-by-transform-md="true">http://127.0.0.1:8000/</code>).

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- USAGE --->
<!-- ! --------- --->

## 💡 Использование <span id="usage"></span>

После завершения этапа [**Начало работы**](#quick-start) проект будет доступен по вашему доменному имени (или на <code encoded-by-transform-md="true">http://localhost:8000/</code>, если используется конфигурация <code encoded-by-transform-md="true">dev</code>).

<p align="right">(<a href="#readme-top">наверх</a>)</p>

### 🎛️ Панель администратора <span id="admin-panel"></span>

> [!NOTE]
> Панель администратора Django — это личный кабинет владельца сайта. Через неё можно смотреть заявки клиентов и менять отдельные настройки сайта (например, домен и цену через <code encoded-by-transform-md="true">SiteConfig</code>). Это не CMS: страницы сайта здесь не редактируются — они собираются на этапе сборки проекта.

Для доступа к административному интерфейсу перейдите на страницу <code encoded-by-transform-md="true">/admin/</code>:

```
https://your-domain.com/admin/
```

Для входа используйте учётные данные суперпользователя. Если суперпользователь ещё не создан, воспользуйтесь инструкцией из раздела [Создание суперпользователя](#docker-create-superuser).

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- DEVELOPMENT CHALLENGES --->
<!-- ! -------------------------- --->

## 🧠 Сложности при разработке <span id="development-challenges"></span>

- **Интеграция Gulp и Django:** настройка сборки так, чтобы Nunjucks компилировался в корректные Django-шаблоны. Потребовалось изолировать управляющие теги (<code encoded-by-transform-md="true">{% raw %}</code>) и настроить правильное распределение готовых ресурсов по папкам <code encoded-by-transform-md="true">static/</code> и <code encoded-by-transform-md="true">templates/</code>.
- **Оптимизация LCP при использовании WebGL:** загрузка Three.js блокировала отрисовку первого экрана. Проблема решена отложенной инициализацией через динамические импорты и <code encoded-by-transform-md="true">requestIdleCallback</code>, а также использованием 2D-картинок в качестве заглушек до появления холста (<code encoded-by-transform-md="true">&lt;canvas&gt;</code>).
- **Сетевая изоляция в Docker:** настройка безопасного взаимодействия контейнеров (Gunicorn, PostgreSQL, Nginx) в единой изолированной сети (например <code encoded-by-transform-md="true">polimerbeton&#8209;app&#8209;network&#8209;prod</code>, см. файл <code encoded-by-transform-md="true">docker&#8209;compose.prod.yml</code>) и корректное подключение общих томов для SSL-сертификатов и статических файлов.
- **Выборочное развертывание (CI/CD):** настройка GitHub Actions так, чтобы при отправке изменений в ветку <code encoded-by-transform-md="true">main</code> пересобирался _**только**_ контейнер с приложением (<code encoded-by-transform-md="true">app</code>), не вызывая пересборки контейнеров базы данных и прокси-сервера.
- **Двухканальная отправка почты:** реализация независимых каналов уведомлений владельца сайта (SMTP и Mailjet HTTP API) о заявках клиентов, активируемых через переменные окружения в процессе развёртывания. Mailjet, как резервный вариант, позволяет обходить блокировки SMTP-портов на VPS без изменения кода.
- **Анализ производительности:** оптимизация DOM-структуры и внедрение критического CSS для достижения высоких показателей Core Web Vitals.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- KEY SKILLS --->
<!-- ! -------------- --->

## 📈 Полученные навыки <span id="key-skills"></span>

- **Дизайн и адаптивная вёрстка:** проектирование макетов в **Figma** и их перенос в код.
- **Серверная и клиентская разработка:** серверная логика на **Django**, запуск приложения через WSGI-сервер **Gunicorn**, интеграция с СУБД **PostgreSQL**, шифрование на уровне ORM и клиентская логика на **TypeScript**.
- **3D-графика (WebGL):** создание 3D-моделей в **Blender** и их асинхронная отрисовка на базе **Three.js** с сохранением целевых показателей загрузки (LCP/FCP).
- **Автоматизация сборки:** настройка Gulp-конфигурации (Nunjucks, Sass, Esbuild, Sharp, SVGO, PostHTML, PostCSS) для генерации готовых Django-шаблонов и оптимизированных ресурсов.
- **Инфраструктура:** контейнеризация в **Docker** и **Docker Compose** (включая отдельную конфигурацию для VPS с включенным <code encoded-by-transform-md="true">SELinux</code>), настройка сетевого взаимодействия контейнеров, а также монтирование общих томов для хранения SSL-сертификатов, базы данных и статики.
- **Веб-сервер и безопасность:** настройка **Nginx-proxy** для приема трафика и перенаправления его в веб-приложение, автоматическая генерация конфигурации Nginx (маршрутизации) через **docker-gen**, а также управление SSL-сертификатами через **ACME Companion** (Let's Encrypt).
- **Автоматическое развертывание:** настройка обновления основного приложения через **GitHub Actions** по протоколу **SSH** (с пересборкой только контейнера приложения, без пересборки контейнеров базы данных и прокси-сервера).
- **Оптимизация показателей Core Web Vitals:** внедрение критического CSS, предзагрузка ключевых ресурсов.
- **Контроль качества:** настройка линтинга (Husky, ESLint, Stylelint), форматирования (Prettier) и ручного кроссбраузерного тестирования вёрстки (**Playwright**).

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- ROADMAP --->
<!-- ! ----------- --->

## 🗺️ Дорожная карта <span id="roadmap"></span>

- [x] Проектирование интерфейсов в **Figma** и их вёрстка:
  - [x] Основные страницы:
    - [x] <code encoded-by-transform-md="true">index.html</code>
    - [x] <code encoded-by-transform-md="true">privacy.html</code>
  - [x] Страницы ответов сервера:
    - [x] <code encoded-by-transform-md="true">404.html</code>
    - [x] <code encoded-by-transform-md="true">500.html</code>
    - [x] <code encoded-by-transform-md="true">success.html</code>
    - [x] <code encoded-by-transform-md="true">fail.html</code>
    - [x] <code encoded-by-transform-md="true">updated.html</code>
    - [x] <code encoded-by-transform-md="true">limit&#8209;exceeded.html</code>
  - [x] HTML-шаблон для e-mail уведомлений
- [x] Адаптивная вёрстка на базе **Bootstrap**
- [x] Интеграция динамических компонентов интерфейса:
  - [x] Интерактивная 3D-сцена со сферами на базе **Three.js** с отложенной инициализацией
  - [x] 3D-эффекты наведения на карточки в секциях <code encoded-by-transform-md="true">#examples</code> и <code encoded-by-transform-md="true">#legal</code> (**Vanilla Tilt**)
- [x] Автоматизация сборки клиентской части на **Gulp 5** (Nunjucks, Sass, TypeScript, оптимизация ресурсов)
- [x] Инфраструктура контроля качества кода (QA):
  - [x] Автоматическая проверка коммитов через Git-хуки (**Husky**, **lint-staged**, **commitlint**)
  - [x] Статический анализ и форматирование кода (**ESLint**, **Stylelint** + **Browserslist**, **Prettier**, **EditorConfig**)
  - [x] Внедрение возможности ручного кроссбраузерного тестирования вёрстки с помощью **Playwright**
- [x] Интеграция вёрстки в шаблоны **Django**
- [x] Проектирование архитектуры БД в **PostgreSQL**
- [x] Кастомизация панели администратора (**django-admin**) под текущие модели данных
- [x] Интернационализация и локализация панели администратора
- [x] SEO-оптимизация: динамическая генерация карты сайта (**Django Sitemaps**) и создание мета-файлов (<code encoded-by-transform-md="true">robots.txt</code>, <code encoded-by-transform-md="true">humans.txt</code>) для поисковых систем
- [x] Подсистема обработки форм: клиентская маска ввода (**inputmask**), серверная валидация данных и уведомление клиента о статусе отправки
- [x] Антиспам-механизм формы: разрешено максимум 3 отправки в час; счётчик автоматически сбрасывается через час.
- [x] Разработка сервиса отправки электронных писем (уведомлений) владельцу по протоколу **SMTP**
- [x] Разработка альтернативного сервиса отправки писем (уведомлений) владельцу через **Mailjet** API
- [x] Внедрение механизмов шифрования и защиты персональных данных
- [x] Реализация механизма управления пользовательским согласием (**Cookie Consent**)
- [x] Интеграция сторонних метрик (**Google Analytics + Yandex Metrica**) с соблюдением политики Cookie
- [x] Контейнеризация и автоматизация развертывания проекта с использованием **Docker:**
  - [x] Создание шаблонов для конфигураций сред окружения (<code encoded-by-transform-md="true">.env.dev</code>, <code encoded-by-transform-md="true">.env.staging</code> и <code encoded-by-transform-md="true">.env.prod</code>)
  - [x] Подготовка **Dockerfile** и **Dockerfile.prod**
  - [x] Оркестрация контейнеров (**Django**, **PostgreSQL**, **Nginx-proxy**, **ACME Companion**) через <code encoded-by-transform-md="true">docker&#8209;compose</code> (поддержка <code encoded-by-transform-md="true">dev</code>, <code encoded-by-transform-md="true">staging</code>, <code encoded-by-transform-md="true">prod</code> и варианта <code encoded-by-transform-md="true">prod + selinux</code>)
  - [x] Настройка веб-сервера **Nginx** (обратный прокси) и автоматизация выдачи SSL-сертификатов через **ACME Companion**
- [x] Автоматизация **CI/CD** через **GitHub Actions:**
  - [x] Автоматическая сборка и развертывание при обновлении ветки <code encoded-by-transform-md="true">main</code> (по умолчанию отключено)

Полный список планируемых функций и известных проблем доступен в разделе [Issues][issues-url].

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- LICENSE --->
<!-- ! ----------- --->

## 📄 Лицензия <span id="license"></span>

Copyright © 2024–2026 [aLeeTheY](https://github.com/aLeeTheY)

Проект распространяется по лицензии [**PolyForm Noncommercial License 1.0.0**](https://polyformproject.org/licenses/noncommercial/1.0.0) и открыт для личного использования, обучения, исследований и некоммерческих целей. Коммерческое использование, перепродажа или использование в коммерческих продуктах запрещены.

Подробные условия и ограничения описаны в файле [<code encoded-by-transform-md="true">LICENSE</code>][license-url].

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- CONTACT --->
<!-- ! ----------- --->

## 🤝 Контакты <span id="contact"></span>

<!-- [![GitHub][GitHub-logo]](https://github.com/aLeeTheY)
[![Telegram][Telegram-logo]](https://t.me/aLeeTheY)
[![Gmail][Gmail-logo]](mailto:aleethey@gmail.com) -->

GitHub: [aLeeTheY](https://github.com/aLeeTheY)
<br/>
Telegram: [@aLeeTheY](https://t.me/aLeeTheY)
<br/>
Email: [aleethey@gmail.com](mailto:aleethey@gmail.com)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- ACKNOWLEDGMENTS --->
<!-- ! ------------------- --->

## 💖 Благодарности <span id="acknowledgments"></span>

[aLeeTheY](https://github.com/aLeeTheY) выражает благодарность разработчикам и сообществам следующих проектов:

- [Blender](https://www.blender.org/)
- [Figma](https://www.figma.com/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Python](https://www.python.org/)
- [Poetry](https://python-poetry.org/)
- [Django](https://www.djangoproject.com/)
- [Gunicorn](https://gunicorn.org/)
- [PostgreSQL](https://www.postgresql.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Three.js](https://threejs.org/)
- [Vanilla Tilt](https://github.com/micku7zu/vanilla-tilt.js)
- [Sass](https://sass-lang.com/)
- [Bootstrap](https://getbootstrap.com/)
- [Bootstrap Icons](https://icons.getbootstrap.com/)
- [Nunjucks](https://mozilla.github.io/nunjucks/)
- [Inputmask](https://github.com/RobinHerbots/Inputmask)
- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [Gulp](https://gulpjs.com/)
- [Esbuild](https://esbuild.github.io/)
- [Sharp](https://sharp.pixelplumbing.com/)
- [SVGO](https://github.com/svg/svgo)
- [PostCSS](https://postcss.org/)
- [PostHTML](https://github.com/posthtml/posthtml)
- [EditorConfig](https://editorconfig.org/)
- [Browserslist](https://github.com/browserslist/browserslist)
- [ESLint](https://eslint.org/)
- [Stylelint](https://stylelint.io/)
- [Prettier](https://prettier.io/)
- [Husky](https://typicode.github.io/husky/)
- [lint-staged](https://github.com/lint-staged/lint-staged)
- [Commitlint](https://commitlint.js.org/)
- [Playwright](https://playwright.dev/)
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Nginx](https://nginx.org/)
- [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy)
- [docker-gen](https://github.com/nginx-proxy/docker-gen)
- [ACME Companion](https://github.com/nginx-proxy/acme-companion)
- [Let's Encrypt](https://letsencrypt.org/)
- [Git](https://git-scm.com/)
- [GitHub](https://github.com/)
- [GitHub Actions](https://github.com/features/actions)
- [PolyForm Project](https://polyformproject.org/)
- [Mailjet](https://www.mailjet.com/)
- [Chocolatey](https://chocolatey.org/)
- [FFmpeg](https://www.ffmpeg.org/)
- [gifsicle](https://github.com/kohler/gifsicle)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools)
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview)

Без этих инструментов разработка данного проекта была бы **невозможна**.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- MARKDOWN LINKS --->
<!-- ! ------------------ --->

<!-- * shields --->

[contributors-shield]: https://img.shields.io/github/contributors/aLeeTheY/PolimerBeton.svg?style=for-the-badge
[contributors-url]: https://github.com/aLeeTheY/PolimerBeton/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/aLeeTheY/PolimerBeton.svg?style=for-the-badge
[forks-url]: https://github.com/aLeeTheY/PolimerBeton/network/members
[stars-shield]: https://img.shields.io/github/stars/aLeeTheY/PolimerBeton.svg?style=for-the-badge
[stars-url]: https://github.com/aLeeTheY/PolimerBeton/stargazers
[issues-shield]: https://img.shields.io/github/issues/aLeeTheY/PolimerBeton.svg?style=for-the-badge
[issues-url]: https://github.com/aLeeTheY/PolimerBeton/issues
[last-commit-shield]: https://img.shields.io/github/last-commit/aLeeTheY/PolimerBeton?style=for-the-badge
[repo-size-shield]: https://img.shields.io/github/repo-size/aLeeTheY/PolimerBeton?style=for-the-badge

<!-- [license-shield]: https://img.shields.io/github/license/aLeeTheY/PolimerBeton.svg?style=for-the-badge -->

[license-shield]: https://img.shields.io/badge/License-PolyForm_Noncommercial-critical?style=for-the-badge
[license-url]: https://github.com/aLeeTheY/PolimerBeton/blob/main/LICENSE

<!-- * techologies --->

[Nunjucks-logo]: https://custom-icon-badges.demolab.com/badge/Nunjucks-3d8137?logo=nunjucks&style=for-the-badge
[Nunjucks-url]: https://mozilla.github.io/nunjucks/
[Sass-logo]: https://img.shields.io/badge/Sass-C69?logo=sass&logoColor=fff&style=for-the-badge
[Sass-url]: https://sass-lang.com/
[Bootstrap-logo]: https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=fff&style=for-the-badge
[Bootstrap-url]: https://getbootstrap.com/
[TypeScript-logo]: https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=fff&style=for-the-badge
[TypeScript-url]: https://www.typescriptlang.org/
[Python-logo]: https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=fff&style=for-the-badge
[Python-url]: https://www.python.org/
[Django-logo]: https://img.shields.io/badge/Django-%23092E20.svg?logo=django&logoColor=white&style=for-the-badge
[Django-url]: https://www.djangoproject.com/
[Poetry-logo]: https://custom-icon-badges.demolab.com/badge/Poetry-1F293A?logo=poetry&style=for-the-badge
[Poetry-url]: https://python-poetry.org/
[Docker-logo]: https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=fff&style=for-the-badge
[Docker-url]: https://www.docker.com/
[Docker-Compose-logo]: https://img.shields.io/badge/Docker-Compose-blue?style=for-the-badge&logo=docker&logoColor=white
[Docker-Compose-url]: https://docs.docker.com/compose/
[Postgres-logo]: https://img.shields.io/badge/Postgres-%23316192.svg?logo=postgresql&logoColor=white&style=for-the-badge
[Postgres-url]: https://www.postgresql.org/
[Git-logo]: https://img.shields.io/badge/Git-F05032?logo=git&logoColor=fff&style=for-the-badge
[Git-url]: https://git-scm.com/
[GitHub-logo]: https://img.shields.io/badge/github-121011?style=for-the-badge&logo=github&logoColor=white
[GitHub-url]: https://github.com/
[GithubPages-logo]: https://img.shields.io/badge/github%20pages-121013?style=for-the-badge&logo=github&logoColor=white
[GithubPages-url]: https://pages.github.com/
[GitHubActions-logo]: https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white&style=for-the-badge
[GitHubActions-url]: https://github.com/features/actions
[Nginx-logo]: https://img.shields.io/badge/nginx-009639?logo=nginx&logoColor=fff&style=for-the-badge
[Nginx-url]: https://nginx.org/
[NodeJS-logo]: https://img.shields.io/badge/Node.js-6DA55F?logo=node.js&logoColor=white&style=for-the-badge
[NodeJS-url]: https://nodejs.org/
[npm-logo]: https://img.shields.io/badge/npm-CB3837?logo=npm&logoColor=fff&style=for-the-badge
[npm-url]: https://www.npmjs.com/
[Gulp-logo]: https://img.shields.io/badge/GULP-%23CF4647.svg?style=for-the-badge&logo=gulp&logoColor=white
[Gulp-url]: https://gulpjs.com/
[Browserslist-logo]: https://custom-icon-badges.demolab.com/badge/browserslist-1d1d1d?logo=browserslist&style=for-the-badge
[Browserslist-url]: https://github.com/browserslist/browserslist
[ThreeJS-logo]: https://img.shields.io/badge/threedotjs-%23000000.svg?style=for-the-badge&logo=threedotjs&logoColor=white
[ThreeJS-url]: https://threejs.org/
[acme-companion-logo]: https://custom-icon-badges.demolab.com/badge/acme%20companion-4d70d5?logo=zerossl_white&style=for-the-badge
[acme-companion-url]: https://github.com/nginx-proxy/acme-companion

<!-- * linters & code format --->

[ESLint-logo]: https://img.shields.io/badge/ESLint-4B3263?style=for-the-badge&logo=eslint&logoColor=white
[ESLint-url]: https://eslint.org/
[Stylelint-logo]: https://custom-icon-badges.demolab.com/badge/Stylelint-1b1b1d?logo=stylelint&style=for-the-badge
[Stylelint-url]: https://stylelint.io/
[Prettier-logo]: https://img.shields.io/badge/prettier-F7B93E.svg?style=for-the-badge&logo=prettier&logoColor=black
[Prettier-url]: https://prettier.io/
[EditorConfig-logo]: https://custom-icon-badges.demolab.com/badge/EditorConfig-010101?logo=editorconfig&style=for-the-badge
[EditorConfig-url]: https://editorconfig.org/
[Commitlint-logo]: https://custom-icon-badges.demolab.com/badge/Commitlint-1b1b1f?logo=commitlint&style=for-the-badge
[Commitlint-url]: https://commitlint.js.org/
[lint-staged-logo]: https://custom-icon-badges.demolab.com/badge/Lint--Staged-ffffff?logo=lintstaged&style=for-the-badge
[lint-staged-url]: https://github.com/lint-staged/lint-staged
[Husky-logo]: https://custom-icon-badges.demolab.com/badge/Husky-607d8b?logo=husky-vscode&style=for-the-badge
[Husky-url]: https://typicode.github.io/husky/
[Playwright-logo]: https://custom-icon-badges.demolab.com/badge/Playwright-242526?logo=playwright&style=for-the-badge
[Playwright-url]: https://playwright.dev/

<!-- * ide & workspace --->

[VSCode-logo]: https://custom-icon-badges.demolab.com/badge/Visual%20Studio%20Code-0d1014?logo=vscode&logoColor=white&style=for-the-badge
[VSCode-url]: https://code.visualstudio.com/
[Figma-logo]: https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white
[Figma-url]: https://www.figma.com/
[Blender-logo]: https://img.shields.io/badge/blender-%23F5792A.svg?style=for-the-badge&logo=blender&logoColor=white
[Blender-url]: https://www.blender.org/

<!-- * browsers --->

[Opera-logo]: https://img.shields.io/badge/Opera-FF1B2D?logo=Opera&logoColor=white&style=for-the-badge
[Opera-url]: https://www.opera.com/
[GoogleChrome-logo]: https://img.shields.io/badge/Google%20Chrome-4285F4?logo=GoogleChrome&logoColor=white&style=for-the-badge
[GoogleChrome-url]: https://www.google.com/chrome/
[MicrosoftEdge-logo]: https://custom-icon-badges.demolab.com/badge/Microsoft%20Edge-2771D8?logo=edge-white&logoColor=white&style=for-the-badge
[MicrosoftEdge-url]: https://www.microsoft.com/en-us/edge/
[Firefox-logo]: https://img.shields.io/badge/Firefox-FF7139?logo=firefoxbrowser&logoColor=white&style=for-the-badge
[Firefox-url]: https://www.firefox.com/
[Yandex-logo]: https://custom-icon-badges.demolab.com/badge/Yandex%20Browser-F03911?logo=yandex-browser&style=for-the-badge
[Yandex-url]: https://browser.yandex.com/

<!-- * other --->

<!-- [Mailjet-url]: https://www.mailjet.com/
[Vanilla-Tilt-url]: https://github.com/micku7zu/vanilla-tilt.js/ -->

<!-- * contacts --->

<!-- [GitHub-logo]: https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white
[Telegram-logo]: https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white
[Gmail-logo]: https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white -->

<!-- ! --- MARKDOWN ASSETS --->
<!-- ! ------------------- --->

[01-website-walkthrough]: docs/assets/01__website_walkthrough.gif
[02-pages-walkthrough]: docs/assets/02__pages_walkthrough.gif
[03-threejs-interactivity]: docs/assets/03__threejs_interactivity.gif
[04-vanilla-tilt-effects]: docs/assets/04__vanilla_tilt_effects.gif
[05-fullstack-workflow]: docs/assets/05__fullstack_workflow.gif
