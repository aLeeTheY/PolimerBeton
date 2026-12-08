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
    🏗️ Polymer concrete business website featuring interactive 3D graphics and a contact form, powered by Django and deployed with Docker.
    <br />
    <br />
    <img src="docs/assets/00__repo_cover.png" alt="Repository Cover" width="100%" />
    <hr />
    <b><a href="https://aleethey.github.io/PolimerBeton/">Live Demo</a></b>
    &middot;
    <b><a href="https://github.com/aLeeTheY/PolimerBeton/issues/new?labels=bug&template=bug-report---.md">Report a Bug</a></b>
    <hr />
  </p>
</div>

<!-- ! --- TABLE OF CONTENTS --->
<!-- ! --------------------- --->

<details>
  <summary>📦 Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">ℹ️ About the Project</a>
      <ul>
        <li>
          <a href="#showcase">🎬 Showcase</a>
          <ul>
            <li><a href="#landing-showcase">📱 Landing Page Walkthrough (Desktop &amp; Mobile)</a></li>
            <li><a href="#pages-showcase">⚙️ Utility Pages</a></li>
            <li><a href="#threejs-showcase">🪐 Interactive 3D Spheres (Three.js)</a></li>
            <li><a href="#vanilla-tilt-showcase">🃏 3D Card Tilt Effect (Vanilla Tilt)</a></li>
            <li><a href="#fullstack-showcase">🔄 End-to-End Request Flow (Form ➔ DB ➔ Email)</a></li>
          </ul>
        </li>
        <li>
          <a href="#key-features">✨ Key Features</a>
          <ul>
            <li><a href="#google-lighthouse-benchmark">⚡ Google Lighthouse Benchmark</a></li>
          </ul>
        </li>
        <li><a href="#built-with">🧰 Built With</a></li>
        <li><a href="#project-structure">📂 Project Structure</a></li>
        <li><a href="#supported-browsers">🌐 Supported Browsers</a></li>
      </ul>
    </li>
    <li>
      <a href="#quick-start">🚀 Quick Start</a>
      <ul>
        <li><a href="#clone-repository">1. 📥 Clone the Repository</a></li>
        <li><a href="#env-setup">2. 🔐 Environment Configuration</a></li>
        <li>
          <a href="#deployment-methods">3. 🏗️ Choosing a Deployment Method</a>
          <ul>
            <li>
              <a href="#docker-method">🐳 Option 1: Deployment via Docker Compose (Recommended)</a>
              <ul>
                <li><a href="#docker-prerequisites">📋 Prerequisites</a></li>
                <li>
                  <a href="#docker-build-launch">⚙️ Building and Running the Containers</a>
                  <ul>
                    <li><a href="#docker-create-superuser">👤 Creating a Superuser</a></li>
                    <li><a href="#docker-troubleshooting">🛠️ Troubleshooting (Optional)</a></li>
                  </ul>
                </li>
              </ul>
            </li>
            <li>
              <a href="#native-method">💻 Option 2: Manual Deployment (without Docker)</a>
              <ul>
                <li><a href="#native-prerequisites">📋 Prerequisites</a></li>
                <li><a href="#native-build-frontend">🎨 Building the Client-Side</a></li>
                <li><a href="#native-build-backend">🐍 Setting Up the Backend and Starting the Server</a></li>
              </ul>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <a href="#usage">💡 Usage</a>
      <ul>
        <li><a href="#admin-panel">🎛️ Admin Panel</a></li>
      </ul>
    </li>
    <li><a href="#development-challenges">🧠 Development Challenges</a></li>
    <li><a href="#key-skills">📈 Key Skills</a></li>
    <li><a href="#roadmap">🗺️ Roadmap</a></li>
    <li><a href="#license">📄 License</a></li>
    <li><a href="#contact">🤝 Contact</a></li>
    <li><a href="#acknowledgments">💖 Acknowledgments</a></li>
  </ol>
</details>

<!-- ! --- ABOUT THE PROJECT --->
<!-- ! --------------------- --->

## ℹ️ About the Project <span id="about-the-project"></span>

The goal of this project is to build a multi-page marketing landing page for a polymer concrete business. The site lets customers submit callback requests, while the owner receives instant email notifications and can manage the customer database via the Django admin panel.

> [!NOTE]
> The frontend is built on a custom Gulp setup. Its documentation is available in the repository:
>
> [**Wishbone-plus-Partners**](https://github.com/aLeeTheY/Wishbone-plus-Partners)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- DEMO / SHOWCASE --->
<!-- ! ------------------- --->

### 🎬 Showcase <span id="showcase"></span>

A video demonstration of the project is presented below _(click any image to open the live demo)_:

<div align="center">

#### 📱 Landing Page Walkthrough (Desktop & Mobile) <span id="landing-showcase"></span>

[![Landing page walkthrough][01-website-walkthrough]](https://aleethey.github.io/PolimerBeton/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

#### ⚙️ Utility Pages <span id="pages-showcase"></span>

[![Utility pages][02-pages-walkthrough]](https://aleethey.github.io/PolimerBeton/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

#### 🪐 Interactive 3D Spheres (Three.js) <span id="threejs-showcase"></span>

[![Interactive 3D spheres][03-threejs-interactivity]](https://aleethey.github.io/PolimerBeton/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

#### 🃏 3D Card Tilt Effect (Vanilla Tilt) <span id="vanilla-tilt-showcase"></span>

[![3D card tilt effect][04-vanilla-tilt-effects]](https://aleethey.github.io/PolimerBeton/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

#### 🔄 End-to-End Request Flow (Form ➔ DB ➔ Email) <span id="fullstack-showcase"></span>

[![End-to-end request flow][05-fullstack-workflow]](https://aleethey.github.io/PolimerBeton/)

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- KEY FEATURES --->
<!-- ! ---------------- --->

### ✨ Key Features <span id="key-features"></span>

_For convenience, all information is divided into categories._

<details>
  <summary>🎨 Frontend & Client-Side Logic</summary>

- 🎨 **Custom Design:** All page layouts are designed from scratch in **Figma**.
- 📱 **Responsive Layout:** changes in component properties through a combination of the <code encoded-by-transform-md="true">clamp</code> function and media queries based on **Bootstrap**.
- 🌓 **Dark Theme:** Manual toggle and automatic detection of OS system preferences (<code encoded-by-transform-md="true">prefers&#8209;color&#8209;scheme</code>).
- 🌐 **3D WebGL Graphics:** Asynchronous loading of interactive 3D spheres (rendered via **Three.js**), modeled in **Blender** (<code encoded-by-transform-md="true">.glb</code>).
- ✨ **Micro-interactions & CSS Effects:** 3D card tilt via **vanilla-tilt.js**, decorative CSS animations (<code encoded-by-transform-md="true">@keyframes</code>), and <code encoded-by-transform-md="true">transition</code> of component properties with hardware GPU acceleration (where possible). Animations are paused when an element leaves the viewport to reduce CPU load.
- ⌨️ **Input Masks & Utility Pages:** Client-side input validation using the **inputmask** library, and custom server response pages: **404**, **500**, **success**, **fail**, **update**, and **limit**.
- 🍪 **Cookies & Analytics:** Cookie consent banner. Analytics (**Google Analytics + Yandex Metrica**) are loaded only after explicit user consent.

</details>

<details>
  <summary>⚙️ Backend & Database</summary>

- 🐍 **Django-based Architecture:** Modular project structure (<code encoded-by-transform-md="true">MainApp</code>), dependency management via **Poetry**.
- 🔐 **Data Encryption:** Sensitive customer data is encrypted at the individual field level of **ORM** models before being saved to the database.
- 🌍 **Admin Panel Localization:** Admin interface translation via **GNU Gettext** (<code encoded-by-transform-md="true">.po</code>/<code encoded-by-transform-md="true">.mo</code>). The public site is monolingual (Russian).
- 🛡️ **Two-Tier Form Validation:** Client-side input masks are backed by strict Django server-side validation, so forms are processed correctly even with JavaScript disabled.
- ✉️ **Flexible Email Delivery:** Order notifications are sent via two independent channels — **SMTP** (enabled by default) or **Mailjet HTTP API** (optional, for VPS with blocked SMTP ports). Channels are configured via environment variables during deployment.
- 🚦 **Spam Protection:** Rate limiting — no more than 3 form submissions per client per hour. Flood protection without external CAPTCHA services.
- ⚙️ **Configuration Management:** The <code encoded-by-transform-md="true">SiteConfig</code> database model allows the owner to change the domain displayed on the site and the polymer concrete price via the admin panel without editing code or rebuilding the frontend.

</details>

<details>
  <summary>🐳 Infrastructure, Docker & CI/CD</summary>

- 🐳 **Service Containerization:** Isolation of the application, database, and web server via **Docker** and **Docker Compose** with separate configurations for <code encoded-by-transform-md="true">dev</code>, <code encoded-by-transform-md="true">staging</code>, and <code encoded-by-transform-md="true">prod</code> (including the <code encoded-by-transform-md="true">prod</code> variant with <code encoded-by-transform-md="true">SELinux</code> support).
- 🔒 **Reverse Proxy & SSL:** Traffic routing via **nginx-proxy**. Automatic updates of its configuration when containers change via **docker-gen**. Issuance and renewal of Let's Encrypt SSL certificates via **acme-companion**.
- 📝 **Environment Variable Templates:** <code encoded-by-transform-md="true">.env.*.template</code> files serve as instructions for manual configuration filling before deployment.
- 🚀 **Auto-deployment:** A **GitHub Actions** pipeline is configured to update containers on a VPS via SSH on pushes to the <code encoded-by-transform-md="true">main</code> branch _(disabled by default)_.

</details>

<details>
  <summary>⚡ Performance & Optimization</summary>

- ⚡ **Deferred WebGL Initialization:** The 3D scene (in <code encoded-by-transform-md="true">index.html</code>) is loaded after the main UI via dynamic imports (<code encoded-by-transform-md="true">import()</code>) and <code encoded-by-transform-md="true">requestIdleCallback</code>. Before the <code encoded-by-transform-md="true">&lt;canvas&gt;</code> loads, 2D placeholders (images) are displayed to preserve the LCP metric.
- 🖼️ **Optimized Image Loading:** During the build, images are automatically converted to <code encoded-by-transform-md="true">.avif</code> and <code encoded-by-transform-md="true">.webp</code> with <code encoded-by-transform-md="true">.png</code> fallbacks via <code encoded-by-transform-md="true">&lt;picture&gt;</code>/<code encoded-by-transform-md="true">&lt;source&gt;</code> tags.
- 🎯 **Critical CSS & Prioritization:** Critical CSS is inlined into the HTML for instant rendering. <code encoded-by-transform-md="true">.woff2</code> fonts and the background image of the <code encoded-by-transform-md="true">#hero</code> section are preloaded in <code encoded-by-transform-md="true">&lt;head&gt;</code>.
- 🏗️ **Automated Build Pipeline:** Gulp compiles **Nunjucks** into Django templates, TypeScript into JavaScript via **Esbuild**, optimizes raster and vector graphics (**Sharp**, **SVGO**), and processes generated HTML and CSS via PostHTML and PostCSS respectively.

</details>

<details>
  <summary>🛡️ Code Quality & Linting</summary>

- 🖥️ **Cross-Browser Layout Testing:** Different web engines (Chromium, WebKit, Firefox) can optionally be launched via **Playwright** for manual layout testing and debugging (finding visual bugs and unsupported CSS properties).
- 🛑 **Protection Against Incompatible CSS Properties:** **Browserslist** (<code encoded-by-transform-md="true">.browserslistrc</code>) is integrated with **Stylelint** via the <code encoded-by-transform-md="true">stylelint&#8209;no&#8209;unsupported&#8209;browser&#8209;features</code> plugin. **lint-staged** blocks commits if **Stylelint** finds errors, including the use of CSS properties unsupported by target browsers.
- 📏 **Linting & Formatting:** Code checks before commit via **Husky**, **lint-staged**, **ESLint**, **Stylelint**, and formatting via **Prettier**.
- 📝 **Commit Convention:** Commit message format control via **commitlint**.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

#### ⚡ Google Lighthouse Benchmark <span id="google-lighthouse-benchmark"></span>

Below are the **Google Lighthouse** benchmark results for the desktop and mobile versions:

<div align="center">

|                          🖥️ Desktop Version                          |                         📱 Mobile Version                          |
| :------------------------------------------------------------------: | :----------------------------------------------------------------: |
| ![Lighthouse Desktop](docs/assets/benchmark/lighthouse__desktop.png) | ![Lighthouse Mobile](docs/assets/benchmark/lighthouse__mobile.png) |

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- BUILT WITH --->
<!-- ! -------------- --->

### 🧰 Built With <span id="built-with"></span>

_For convenience, all information is divided into categories._

<details>
<summary>🎨 Frontend & Build Infrastructure</summary>

- [![Nunjucks][Nunjucks-logo]][Nunjucks-url] <sup>— templating engine for building HTML pages (Django templates) from reusable components</sup>
- [![Sass][Sass-logo]][Sass-url] <sup>— CSS preprocessor for styles</sup>
- [![TypeScript][TypeScript-logo]][TypeScript-url] <sup>— strictly typed language for client-side logic development</sup>
- [![Bootstrap][Bootstrap-logo]][Bootstrap-url] <sup>— CSS framework providing a responsive grid and many components</sup>
- [![Three.js][ThreeJS-logo]][ThreeJS-url] <sup>— library for working with 3D on WebGL</sup>
- [![Node.js][NodeJS-logo]][NodeJS-url] <sup>— runtime environment for executing JavaScript code</sup>
  - [![npm][npm-logo]][npm-url] <sup>— package manager and dependency management</sup>
  - [![Gulp][Gulp-logo]][Gulp-url] <sup>— task automation tool for builds</sup>

</details>

<details>
<summary>🐍 Backend & Database</summary>

- [![Python][Python-logo]][Python-url] <sup>— primary server-side language</sup>
- [![Poetry][Poetry-logo]][Poetry-url] <sup>— Python dependency and virtual environment manager</sup>
- [![Django][Django-logo]][Django-url] <sup>— web framework for business logic, ORM, and admin panel</sup>
- [![PostgreSQL][Postgres-logo]][Postgres-url] <sup>— relational database management system</sup>

</details>

<details>
<summary>🧪 Testing</summary>

- [![Playwright][Playwright-logo]][Playwright-url] <sup>— manual layout testing across browser engines: <code encoded-by-transform-md="true">Chromium</code> (Google Chrome), <code encoded-by-transform-md="true">Gecko</code> (Mozilla Firefox), and <code encoded-by-transform-md="true">WebKit</code> (Safari)</sup>

</details>

<details>
<summary>🐳 Docker & Deployment Infrastructure</summary>

- [![Docker][Docker-logo]][Docker-url] <sup>— containerization of application services</sup>
- [![Docker Compose][Docker-Compose-logo]][Docker-Compose-url] <sup>— orchestration of multi-container environments (<code encoded-by-transform-md="true">dev</code>, <code encoded-by-transform-md="true">staging</code>, <code encoded-by-transform-md="true">prod</code>)</sup>
- [![Nginx][Nginx-logo]][Nginx-url] <sup>— reverse proxy server (**nginx-proxy**) for traffic routing</sup>
- [![ACME Companion][acme-companion-logo]][acme-companion-url] <sup>— automatic issuance and renewal of Let's Encrypt SSL certificates</sup>

</details>

<details>
<summary>🛡️ Code Quality (QA)</summary>

- [![Husky][Husky-logo]][Husky-url] <sup>— management of automatic Git hooks</sup>
  - [![lint-staged][lint-staged-logo]][lint-staged-url] <sup>— running linters and formatters on files before committing (<code encoded-by-transform-md="true">pre&#8209;commit</code>)</sup>
  - [![Commitlint][Commitlint-logo]][Commitlint-url] <sup>— validation of Git commit messages against standards (Conventional Commits)</sup>
- [![Browserslist][Browserslist-logo]][Browserslist-url] <sup>— list of target browsers and their minimum versions</sup>
- [![EditorConfig][EditorConfig-logo]][EditorConfig-url] <sup>— unified code style for various editors</sup>
- [![ESLint][ESLint-logo]][ESLint-url] <sup>— linter for finding errors in TypeScript and JavaScript code</sup>
- [![Stylelint][Stylelint-logo]][Stylelint-url] <sup>— linter for finding errors in CSS and SCSS code</sup>
- [![Prettier][Prettier-logo]][Prettier-url] <sup>— automatic code formatting</sup>

</details>

<details>
<summary>🌿 Version Control & Infrastructure</summary>

- [![Git][Git-logo]][Git-url] <sup>— version control system</sup>
- [![GitHub][GitHub-logo]][GitHub-url] <sup>— platform for hosting source code and publishing releases</sup>
- [![GitHub Pages][GithubPages-logo]][GithubPages-url] <sup>— static hosting for the live demo version of the website</sup>
- [![GitHub Actions][GitHubActions-logo]][GitHubActions-url] <sup>— automation of CI/CD processes on GitHub</sup>

</details>

<details>
<summary>🖥️ Environment, IDE & Design</summary>

- [![Blender][Blender-logo]][Blender-url] <sup>— 3D asset modeling</sup>
- [![Figma][Figma-logo]][Figma-url] <sup>— UI/UX design tool</sup>
- [![Visual Studio Code][VSCode-logo]][VSCode-url] <sup>— code editor</sup>

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- PROJECT STRUCTURE --->
<!-- ! --------------------- --->

### 📂 Project Structure <span id="project-structure"></span>

Key project directories and files:

```text
PolimerBeton/
│
├── .github/
│   └── workflows/
│       └── update_website_by_ssh.prod.yml          # GitHub CI/CD workflow: update the site on the host on pushes to the `main` branch
│
├── .husky/                                         # Git hooks
├── .vscode/
│
├── deploy/                                         # web server configuration files
│   ├── apache/                                     # Apache configs (not used in the project)
│   │   └── .htaccess
│   │
│   ├── nginx/                                      # main Nginx configuration
│   │   ├── Dockerfile
│   │   └── nginx.conf
│   │
│   ├── nginx-proxy/                                # Nginx-proxy (automatic SSL / reverse proxy)
│   │   ├── vhost.d/
│   │   │   └── default
│   │   │
│   │   ├── .dockerignore
│   │   ├── custom.conf
│   │   └── Dockerfile
│   │
│   └── templates/                                  # templates for docker-gen (used by Nginx-proxy)
│       └── docker-gen/
│
├── docs/                                           # miscellaneous project files
│   ├── assets/                                     # assets for README.md
│   ├── database/                                   # database schema
│   └── utils/                                      # utility scripts for processing README.md
│
├── env/                                            # environment variable (.env) file templates for different build scenarios (dev, prod, staging)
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
│   │   │   └── MainApp/                            # source code of the main Django app
│   │   │       ├── migrations/                     # database migrations
│   │   │       │
│   │   │       ├── static/
│   │   │       │   └── MainApp/                    # site static files | generated at build time
│   │   │       │       └── .gitkeep
│   │   │       │
│   │   │       ├── templates/
│   │   │       │   ├── email/
│   │   │       │   │   └── message_template.html   # email template
│   │   │       │   │
│   │   │       │   ├── MainApp/                    # main site page templates (index.html, 404.html, etc.) | generated at build time
│   │   │       │   │   └── .gitkeep
│   │   │       │   │
│   │   │       │   └── meta/                       # site meta files (robots.txt, humans.txt, etc.) | generated at build time
│   │   │       │       └── .gitkeep
│   │   │       │
│   │   │       ├── __init__.py
│   │   │       ├── admin.py                        # admin panel customization
│   │   │       ├── apps.py
│   │   │       ├── context_processors.py           # context processors used in templates
│   │   │       ├── forms.py                        # form validator
│   │   │       ├── models.py                       # database models
│   │   │       ├── sitemaps.py                     # sitemap.xml generator
│   │   │       ├── tests.py                        # unit tests file
│   │   │       ├── urls.py                         # main site URL routes (MainApp only)
│   │   │       └── views.py                        # request handling (business logic)
│   │   │
│   │   ├── config/                                 # global Django project configuration
│   │   │   ├── settings/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── base.py                         # shared settings for dev and prod
│   │   │   │   ├── dev.py                          # settings for dev-mode builds
│   │   │   │   └── prod.py                         # settings for prod-mode builds
│   │   │   │
│   │   │   ├── __init__.py
│   │   │   ├── asgi.py
│   │   │   ├── urls.py                             # global site URL routes
│   │   │   └── wsgi.py
│   │   │
│   │   ├── locale/                                 # translation files for the admin panel
│   │   │   └── ru/
│   │   │       └── LC_MESSAGES
│   │   │           ├── django.mo                   # compiled translations (gettext)
│   │   │           └── django.po                   # translation source (gettext)
│   │   │
│   │   ├── scripts/                                # Django app startup scripts for Docker (dev and prod)
│   │   │   ├── entrypoint.prod.sh
│   │   │   └── entrypoint.sh
│   │   │
│   │   ├── manage.py                               # CLI for managing the Django project
│   │   ├── poetry.lock                             # locked dependencies for the Python virtual env (.venv)
│   │   └── pyproject.toml                          # Python project description and dependencies for the Python virtual env (.venv)
│   │
│   ├── frontend/
│   │   ├── gulp/                                   # Gulp bundler configuration
│   │   │   ├── config/                             # config files (CLI keys, src/ and build/ paths, FTP)
│   │   │   ├── helpers/                            # helper scripts
│   │   │   │
│   │   │   └── tasks/                              # main Gulp scripts
│   │   │       ├── assets/                         # asset-processing scripts (fonts, vector icons, raster images, etc.)
│   │   │       │
│   │   │       ├── core/
│   │   │       │   ├── dev/
│   │   │       │   │   ├── server.js               # dev server launcher
│   │   │       │   │   └── watch.js                # real-time file change watchers
│   │   │       │   │
│   │   │       │   ├── clean.js                    # build cleanup script
│   │   │       │   └── main-tasks.js               # main build pipelines
│   │   │       │
│   │   │       ├── html/
│   │   │       ├── meta/
│   │   │       ├── scripts/
│   │   │       ├── styles/
│   │   │       └── utils/                          # scripts with extra functionality (revision, archiving, etc.)
│   │   │
│   │   ├── src/                                    # frontend source code
│   │   │   ├── assets/                             # assets
│   │   │   │   ├── audio/
│   │   │   │   ├── fonts/
│   │   │   │   ├── icons/
│   │   │   │   ├── images/
│   │   │   │   ├── misc/
│   │   │   │   └── videos/
│   │   │   │
│   │   │   ├── html/                               # page templates
│   │   │   ├── i18n/                               # internationalization / translations
│   │   │   ├── libs/                               # third-party JS libraries
│   │   │   ├── meta/                               # meta file templates (robots.txt, sitemap.xml, etc.)
│   │   │   ├── scss/                               # styles (Sass format)
│   │   │   ├── ts/                                 # scripts (TypeScript format)
│   │   │   │
│   │   │   └── site.config.json                    # URL configs for different build scenarios
│   │   │
│   │   ├── tests/
│   │   │   └── playwright/                         # optional launch of web engines (Chrome, Firefox or Safari) via Playwright for manual layout testing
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
│   ├── Dockerfile                                  # Docker image build script (dev mode)
│   └── Dockerfile.prod                             # Docker image build script (prod mode)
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
├── docker-compose.prod-selinux.yml                 # production deployment configuration for SELinux-enabled systems
├── docker-compose.prod.yml                         # production deployment configuration
├── docker-compose.staging.yml                      # staging deployment configuration
├── docker-compose.yml                              # development deployment configuration
├── LICENSE
├── package-lock.json
├── package.json
├── prettier.config.mts
├── README.md
├── README.ru.md
└── tsconfig.json
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- SUPPORTED BROWSERS --->
<!-- ! ---------------------- --->

### 🌐 Supported Browsers <span id="supported-browsers"></span>

The website has been tested for correct rendering in the following browsers:

- [![Google Chrome][GoogleChrome-logo]][GoogleChrome-url]
- [![Microsoft Edge][MicrosoftEdge-logo]][MicrosoftEdge-url]
- [![Yandex][Yandex-logo]][Yandex-url]
- [![Firefox][Firefox-logo]][Firefox-url]
- [![Opera][Opera-logo]][Opera-url]

> [!IMPORTANT]
> Verified in the latest stable versions of the browsers listed above at the time of release **[3.0.0](https://github.com/aLeeTheY/PolimerBeton/releases/tag/3.0.0)**.
>
> **Last verified: October 9, 2026**

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- QUICK START --->
<!-- ! --------------- --->

## 🚀 Quick Start <span id="quick-start"></span>

_Follow the instructions below to deploy the project correctly._

### 1. 📥 Clone the Repository <span id="clone-repository"></span>

Download this repository as a ZIP archive or clone it using [Git][Git-url] and navigate to the project directory:

```sh
git clone https://github.com/aLeeTheY/PolimerBeton
cd PolimerBeton/
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### 2. 🔐 Environment Configuration <span id="env-setup"></span>

Create configuration files in the <code encoded-by-transform-md="true">env/</code> directory based on the corresponding <code encoded-by-transform-md="true">.env.*.template</code> files. The project supports three environment profiles: **development**, **staging**, and **production**.

> [!IMPORTANT]
> The <code encoded-by-transform-md="true">staging</code> and <code encoded-by-transform-md="true">prod</code> builds are intended for deployment on a public server (VPS/VDS) with a bound domain name, as they include a reverse proxy (**nginx-proxy**) and automatic SSL certificate issuance (**acme-companion**).
> For local deployment of the project on a PC, use the <code encoded-by-transform-md="true">dev</code> profile (<code encoded-by-transform-md="true">docker&#8209;compose.yml</code>).

For example, to prepare the **production** environment, navigate to the <code encoded-by-transform-md="true">env/</code> directory and copy the templates:

```sh
cd env/

cp .env.prod.template .env.prod
cp .env.prod.db.template .env.prod.db
cp .env.prod.proxy-companion.template .env.prod.proxy-companion
```

After that, in **each** of the created files, replace all placeholder values of the form <code encoded-by-transform-md="true">&lt;...&gt;</code> with your own values (detailed explanations are provided in the names of the placeholders inside the templates).

Example of filling out the <code encoded-by-transform-md="true">.env.prod.db</code> file:

<div align="center">

| Original value                                                         | Example value                       | Requirement  |
| :--------------------------------------------------------------------- | :---------------------------------- | :----------: |
| <code encoded-by-transform-md="true">POSTGRES_DB=polimerbeton_db__prod</code>                                    | <code encoded-by-transform-md="true">POSTGRES_DB=polimerbeton_db__prod</code> |   optional   |
| <code encoded-by-transform-md="true">POSTGRES_USER=&lt;YOUR_DATABASE_USERNAME&gt;</code>                               | <code encoded-by-transform-md="true">POSTGRES_USER=admin</code>               | **required** |
| <code encoded-by-transform-md="true">POSTGRES_PASSWORD=&lt;YOUR_DATABASE_PASSWORD__DONT_MATCH_WITH_USERNAME&gt;</code> | <code encoded-by-transform-md="true">POSTGRES_PASSWORD=qwerty123456</code>    | **required** |

</div>

Then return to the project root to continue the build:

```sh
# Return to the project root for subsequent builds
cd ..
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### 3. 🏗️ Choosing a Deployment Method <span id="deployment-methods"></span>

_Further builds depend on your tasks: you can deploy the project in isolated **Docker** containers or run it **locally** on your host machine._

#### 🐳 Option 1: Deployment via Docker Compose (Recommended) <span id="docker-method"></span>

##### 📋 Prerequisites <span id="docker-prerequisites"></span>

Install [Docker][Docker-url] and the [Docker Compose][Docker-Compose-url] plugin.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

##### ⚙️ Building and Running the Containers <span id="docker-build-launch"></span>

Select your preferred configuration file (<code encoded-by-transform-md="true">docker&#8209;compose.*.yml</code>) and start the build:

```sh
# Example for dev configuration:
docker compose up -d --build

# Example for prod configuration:
docker compose -f docker-compose.prod.yml up -d --build
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

###### 👤 Creating a Superuser <span id="docker-create-superuser"></span>

> [!NOTE]
> In <code encoded-by-transform-md="true">dev</code> mode, the administrator account is created automatically on container startup based on the <code encoded-by-transform-md="true">DJANGO_SUPERUSER_*</code> variables.

For <code encoded-by-transform-md="true">staging</code> and <code encoded-by-transform-md="true">prod</code> builds, create the Django **superuser** manually after successfully starting the containers:

```sh
# Via Docker CLI by container name (prod configuration):
docker exec -it polimerbeton-app--prod python manage.py createsuperuser

# Or via Docker Compose by service name (prod configuration):
docker compose -f docker-compose.prod.yml exec app python manage.py createsuperuser
```

Then follow the on-screen instructions. Once these steps are completed, the project is considered successfully deployed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

###### 🛠️ Troubleshooting (Optional) <span id="docker-troubleshooting"></span>

_If there is insufficient RAM or disk space on the VPS, the build may fail. In this case, try a phased build with preliminary Docker cache cleanup._

> [!CAUTION]
> The commands below delete unused Docker images and the builder cache.

1. Clean up unused images and the builder cache:

```sh
docker image prune -f
docker builder prune -f
```

2. Build the main application service (<code encoded-by-transform-md="true">app</code>) separately:

```sh
docker compose -f docker-compose.prod.yml build app
```

3. Clean the intermediate cache again and start the remaining services:

```sh
docker builder prune -f
docker compose -f docker-compose.prod.yml up -d
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

#### 💻 Option 2: Manual Deployment (without Docker) <span id="native-method"></span>

##### 📋 Prerequisites <span id="native-prerequisites"></span>

Make sure [Node.js][NodeJS-url], [Python][Python-url], and [Poetry][Poetry-url] are installed on your system.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

##### 🎨 Building the Client-Side <span id="native-build-frontend"></span>

At the project root, install NPM dependencies and compile the client-side files into the Django static directory:

```sh
# Install NPM dependencies
npm install

# Compile assets and templates for Django
npm run django -w @polimerbeton/frontend
```

> [!NOTE]
> The project can be used as a template (boilerplate) for your own landing pages. To understand the structure of the Gulp pipeline, its flags, and build scenarios, it is recommended to study the project documentation:
>
> [**Wishbone-plus-Partners**](https://github.com/aLeeTheY/Wishbone-plus-Partners).

> [!TIP]
> To work with the client-side in Hot Reload mode, run <code encoded-by-transform-md="true">npm run dev &#8209;w @polimerbeton/frontend</code> in a separate terminal.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

##### 🐍 Setting Up the Backend and Starting the Server <span id="native-build-backend"></span>

Navigate to the <code encoded-by-transform-md="true">src/backend/</code> directory, install Python dependencies, and activate the virtual environment:

```sh
cd src/backend/

# Install dependencies via Poetry and activate .venv
poetry install
poetry shell
```

Initialize the database and build static files:

```sh
# Create database migrations (if necessary)
python manage.py makemigrations

# Apply database migrations
python manage.py migrate

# Build static files
python manage.py collectstatic --noinput
```

Create a Django administrator account:

```sh
python manage.py createsuperuser
```

Start the local development server:

```sh
python manage.py runserver
```

By default, the test server will be available at <code encoded-by-transform-md="true">http://localhost:8000/</code> (<code encoded-by-transform-md="true">http://127.0.0.1:8000/</code>).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- USAGE --->
<!-- ! --------- --->

## 💡 Usage <span id="usage"></span>

After completing the [**Quick Start**](#quick-start) step, the project will be available at your domain name (or at <code encoded-by-transform-md="true">http://localhost:8000/</code> if using the development configuration).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### 🎛️ Admin Panel <span id="admin-panel"></span>

> [!NOTE]
> The Django admin panel is the site owner's dashboard. Through it, the owner can view customer requests and change individual site settings (for example, the domain and price via <code encoded-by-transform-md="true">SiteConfig</code>). It is not a CMS: pages are not edited through it — they are generated during the project build.

To access the administrative interface, navigate to the <code encoded-by-transform-md="true">/admin/</code> page:

```
https://your-domain.com/admin/
```

Log in using the superuser credentials. If a superuser has not been created yet, follow the instructions in the [Creating a Superuser](#docker-create-superuser) section.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- DEVELOPMENT CHALLENGES --->
<!-- ! -------------------------- --->

## 🧠 Development Challenges <span id="development-challenges"></span>

- **Integrating Gulp and Django:** configuring the build so that Nunjucks compiles into valid Django templates. This required isolating control tags (<code encoded-by-transform-md="true">{% raw %}</code>) and establishing the correct distribution of compiled assets into the <code encoded-by-transform-md="true">static/</code> and <code encoded-by-transform-md="true">templates/</code> directories.
- **Optimizing LCP with WebGL:** loading Three.js was blocking the initial render. The issue was resolved through deferred initialization using dynamic imports and <code encoded-by-transform-md="true">requestIdleCallback</code>, as well as using 2D images as placeholders before the <code encoded-by-transform-md="true">&lt;canvas&gt;</code> mounts.
- **Network isolation in Docker:** configuring secure interaction between containers (Gunicorn, PostgreSQL, Nginx) within a single isolated network (e.g., <code encoded-by-transform-md="true">polimerbeton&#8209;app&#8209;network&#8209;prod</code>, see the <code encoded-by-transform-md="true">docker&#8209;compose.prod.yml</code> file) and correctly mounting shared volumes for SSL certificates and static files.
- **Selective Deployment (CI/CD):** configuring GitHub Actions so that pushing to the <code encoded-by-transform-md="true">main</code> branch rebuilds _**only**_ the application container (<code encoded-by-transform-md="true">app</code>), without triggering a rebuild of the database and proxy server containers.
- **Dual-channel email delivery:** implementing independent channels for owner notifications (SMTP and Mailjet HTTP API) about client requests, activated via environment variables during the deployment process. Mailjet serves as a fallback to bypass SMTP port blocks on VPS without modifying the code.
- **Performance analysis:** optimizing the DOM structure and injecting critical CSS to achieve high Core Web Vitals scores.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- KEY SKILLS --->
<!-- ! -------------- --->

## 📈 Key Skills <span id="key-skills"></span>

- **Design and responsive layout:** creating mockups in **Figma** and translating them into code (Bootstrap, BEM methodology, dark theme support).
- **Server-side and client-side development:** server-side logic in **Django**, running the application via the **Gunicorn** WSGI server, integration with the **PostgreSQL** DBMS, ORM-level encryption, and client-side logic in **TypeScript**.
- **3D graphics (WebGL):** creating 3D models in **Blender** and their asynchronous rendering via **Three.js** while maintaining target loading metrics (LCP/FCP).
- **Build automation:** configuring the Gulp setup (Nunjucks, Sass, Esbuild, Sharp, SVGO, PostHTML, PostCSS) to generate ready-to-use Django templates and optimized assets.
- **Infrastructure:** containerization with **Docker** and **Docker Compose** (including a separate configuration for VPS with <code encoded-by-transform-md="true">SELinux</code> enabled), configuring container networking, and mounting shared volumes for storing SSL certificates, database, and static files.
- **Web server and security:** configuring **Nginx-proxy** to receive traffic and forward it to the web application, automatic generation of Nginx routing configuration via **docker-gen**, and SSL certificate management via **ACME Companion** (Let's Encrypt).
- **Automated deployment:** configuring application updates via **GitHub Actions** over **SSH** (rebuilding only the application container, without rebuilding the database and proxy server).
- **Optimizing Core Web Vitals:** implementing critical CSS and preloading key resources.
- **Quality assurance:** configuring linting (Husky, ESLint, Stylelint), formatting (Prettier), and manual cross-browser layout testing (**Playwright**).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- ROADMAP --->
<!-- ! ----------- --->

## 🗺️ Roadmap <span id="roadmap"></span>

- [x] Designing interfaces in **Figma** and coding them:
  - [x] Main pages:
    - [x] <code encoded-by-transform-md="true">index.html</code>
    - [x] <code encoded-by-transform-md="true">privacy.html</code>
  - [x] Server response pages:
    - [x] <code encoded-by-transform-md="true">404.html</code>
    - [x] <code encoded-by-transform-md="true">500.html</code>
    - [x] <code encoded-by-transform-md="true">success.html</code>
    - [x] <code encoded-by-transform-md="true">fail.html</code>
    - [x] <code encoded-by-transform-md="true">updated.html</code>
    - [x] <code encoded-by-transform-md="true">limit&#8209;exceeded.html</code>
  - [x] HTML template for e-mail notifications
- [x] Responsive layout based on **Bootstrap**
- [x] Integration of dynamic interface components:
  - [x] Interactive 3D scene with spheres based on **Three.js** with deferred initialization
  - [x] 3D hover effects on cards in the <code encoded-by-transform-md="true">#examples</code> and <code encoded-by-transform-md="true">#legal</code> sections (**Vanilla Tilt**)
- [x] Automation of client-side builds on **Gulp 5** (Nunjucks, Sass, TypeScript, asset optimization)
- [x] Code Quality Assurance (QA) infrastructure:
  - [x] Automated commit checks via Git hooks (**Husky**, **lint-staged**, **commitlint**)
  - [x] Static analysis and code formatting (**ESLint**, **Stylelint** + **Browserslist**, **Prettier**, **EditorConfig**)
  - [x] Implementation of manual cross-browser layout testing capabilities using **Playwright**
- [x] Integration of layout into **Django** templates
- [x] Database architecture design in **PostgreSQL**
- [x] Admin panel (**django-admin**) customization for current data models
- [x] Internationalization and localization of the admin panel
- [x] SEO optimization: dynamic sitemap generation (**Django Sitemaps**) and creation of meta files (<code encoded-by-transform-md="true">robots.txt</code>, <code encoded-by-transform-md="true">humans.txt</code>) for search engines
- [x] Form processing subsystem: client-side input mask (**inputmask**), Django server-side validation, and server response notifications regarding submission status
- [x] Form anti-spam mechanism: maximum 3 submissions per hour allowed; the counter automatically resets after an hour.
- [x] Development of an email notification service (notifications) to the owner via **SMTP** protocol
- [x] Development of an alternative email notification service (notifications) to the owner via **Mailjet** API
- [x] Implementation of encryption and personal data protection mechanisms
- [x] Implementation of user consent management (**Cookie Consent**)
- [x] Integration of third-party analytics (**Google Analytics + Yandex Metrica**) in compliance with Cookie policy
- [x] Containerization and automation of project deployment using **Docker:**
  - [x] Creation of environment configuration templates (for <code encoded-by-transform-md="true">.env.dev</code>, <code encoded-by-transform-md="true">.env.staging</code>, and <code encoded-by-transform-md="true">.env.prod</code>)
  - [x] Preparation of **Dockerfile** and **Dockerfile.prod**
  - [x] Container orchestration (**Django**, **PostgreSQL**, **Nginx-proxy**, **ACME Companion**) via <code encoded-by-transform-md="true">docker&#8209;compose</code> (support for <code encoded-by-transform-md="true">dev</code>, <code encoded-by-transform-md="true">staging</code>, <code encoded-by-transform-md="true">prod</code>, and the <code encoded-by-transform-md="true">prod + selinux</code> variant)
  - [x] **Nginx** web server configuration (reverse proxy) and SSL certificate issuance automation via **ACME Companion**
- [x] **CI/CD** automation via **GitHub Actions:**
  - [x] Automated build and deployment on <code encoded-by-transform-md="true">main</code> branch updates (disabled by default)

A full list of planned features and known issues is available in the [Issues][issues-url] section.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- LICENSE --->
<!-- ! ----------- --->

## 📄 License <span id="license"></span>

Copyright © 2024–2026 [aLeeTheY](https://github.com/aLeeTheY)

The project is distributed under the [**PolyForm Noncommercial License 1.0.0**](https://polyformproject.org/licenses/noncommercial/1.0.0) and is open for personal use, learning, research, and non-commercial purposes. Commercial use, resale, or use in commercial products is prohibited.

The full terms and restrictions are described in the [<code encoded-by-transform-md="true">LICENSE</code>][license-url] file.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- CONTACT --->
<!-- ! ----------- --->

## 🤝 Contact <span id="contact"></span>

<!-- [![GitHub][GitHub-logo]](https://github.com/aLeeTheY)
[![Telegram][Telegram-logo]](https://t.me/aLeeTheY)
[![Gmail][Gmail-logo]](mailto:aleethey@gmail.com) -->

GitHub: [aLeeTheY](https://github.com/aLeeTheY)
<br/>
Telegram: [@aLeeTheY](https://t.me/aLeeTheY)
<br/>
Email: [aleethey@gmail.com](mailto:aleethey@gmail.com)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- ACKNOWLEDGMENTS --->
<!-- ! ------------------- --->

## 💖 Acknowledgments <span id="acknowledgments"></span>

[aLeeTheY](https://github.com/aLeeTheY) thanks the developers and communities behind the following projects:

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

Without these tools, this project would have been **impossible** to build.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- MARKDOWN LINKS --->
<!-- ! ------------------ --->

<!-- * shields -->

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
