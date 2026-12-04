# Many2Mono - Monorepo Migration Tool

## Цель проекта

Инструмент для объединения нескольких git-репозиториев в одну монорепу с сохранением git-истории. Перенос истории не
зависит от языка репозиториев. Генерация Maven-файлов, в том числе BOM (Bill of Materials), вынесена в отдельную группу
таргетов.

## Структура проекта

```
Many2Mono/
├── Makefile              # Основной скрипт сборки
├── config.env.template   # Шаблон конфигурации (скопировать в config.env)
├── config.env            # (создаётся) Конфигурация пользователя
├── repos.txt             # Список репозиториев для миграции
├── templates/            # Шаблоны для генерации файлов
│   ├── common/                        # Экспериментальные общие шаблоны
│   │   ├── gitignore                  # Шаблон .gitignore
│   │   ├── .github/                   # GitHub конфигурация
│   │   │   ├── CODEOWNERS             # Владельцы кода
│   │   │   ├── auto-labeler-config.yaml
│   │   │   ├── release-drafter-config.yml
│   │   │   └── workflows/             # Workflows для PR: labeler, CLA, conventional commits и др.
│   │   └── licence/                   # Лицензионные файлы
│   │       ├── CODE-OF-CONDUCT.md     # Код поведения для монорепы
│   │       ├── CONTRIBUTING.md        # Руководство для контрибьюторов
│   │       ├── LICENSE                # Лицензия проекта
│   │       └── SECURITY.md            # Политика безопасности
│   └── maven/                         # Шаблоны группы maven и экспериментальных Maven-таргетов
│       ├── aggregator-pom.xml         # Шаблон корневого pom.xml
│       ├── parent-pom.xml             # Шаблон parent pom.xml
│       ├── module-bom-pom.xml         # Шаблон BOM модуля
│       ├── root-bom-internal-pom.xml  # Шаблон корневого BOM
│       ├── scm.xml                    # Секция <scm> для rewrite-scm
│       ├── lombok-annotation-processor.xml  # Путь Lombok для add-lombok-processor
│       └── .github/workflows/         # maven-verify, maven-deploy, cleanup-old-maven-pkgs
├── tmp/            # (создаётся) Временные bare-репозитории
├── monorepo/       # (создаётся) Готовая монорепа
│   ├── pom.xml     # (генерируется) Корневой aggregator pom.xml
│   ├── CODE-OF-CONDUCT.md          # (копируется экспериментальным add-licence) Код поведения
│   ├── CONTRIBUTING.md             # (копируется экспериментальным add-licence) Руководство контрибьюторов
│   ├── LICENSE                     # (копируется экспериментальным add-licence) Лицензия
│   ├── SECURITY.md                 # (копируется экспериментальным add-licence) Политика безопасности
│   ├── .gitignore                  # (копируется экспериментальным add-gitignore) Файл gitignore
│   ├── .github/                    # (копируется экспериментальными таргетами) GitHub конфигурация и workflows
│   ├── parent/                     # (генерируется) Parent pom
│   │   └── pom.xml                 # Общий parent для всех модулей
│   ├── bom-internal/               # (генерируется) Корневой BOM
│   │   └── pom.xml                 # Импортирует все BOM-ы модулей
│   └── <subdir>/   # Субдиректории с кодом из каждого репо
│       ├── pom.xml # (с ссылкой на parent)
│       ├── module-1/
│       └── <subdir>-bom-all/        # (генерируется) BOM для этого модуля
│           └── pom.xml             # BOM с dependencyManagement
└── CLAUDE.md       # Этот файл
```

## Формат repos.txt

Одна строка = один репозиторий:
```
URL|субдиректория
```

Пример:
```
https://github.com/Netcracker/qubership-core-utils|core-utils
# закомментированные строки игнорируются
```

## Команды Make

Таргеты разбиты на группы. Группы запускаются в таком порядке, и каждую можно запустить отдельно:

| Группа | Таргеты | Описание |
|--------|---------|----------|
| `make git` | `clone`, `merge`, `checkout-main` | Перенос истории каждого репозитория в его субдиректорию и объединение историй. Не зависит от языка и не требует обязательных параметров |
| `make common` | `add-gitignore`, `add-workflows` | Экспериментальное копирование .gitignore и общей части .github/; запускается вручную |
| `make maven` | `check-config`, `aggregator` | Корневой pom.xml |
| `make finalize` | `commit`, `cherry-pick-init` | Коммит всего, что подготовили предыдущие группы, и cherry-pick этого коммита в `ADDITIONAL_BRANCHES` |
| `make all` | `check-config`, `git`, `maven`, `finalize` | Перенос истории и генерация корневого pom.xml без копирования экспериментальных шаблонов |

Копирование шаблонов выполняется только по явному вызову: `make common`, `make add-licence` или
`make add-maven-workflows`. Запускать их на `main` до `make finalize`.

Отдельные таргеты:

| Команда | Группа | Описание |
|---------|--------|----------|
| `make clone` | git | Клонирование репозиториев в tmp/ |
| `make merge` | git | Создание монорепы из уже склонированных репозиториев, с нуля или поверх `BASE_REPO_URL` |
| `make checkout-main` | git | Переключение монорепы на `main` |
| `make add-licence` | — | Копирование LICENSE, CONTRIBUTING.md и др. в корень, если их там ещё нет, удаление из модулей (экспериментальный, см. «Шаг 6») |
| `make add-gitignore` | common (экспериментальная) | Создание .gitignore в корне монорепы, если его там ещё нет |
| `make add-workflows` | common (экспериментальная) | Копирование файлов из `templates/common/.github/`, которых ещё нет в .github/ монорепы |
| `make check-config` | maven | Проверка параметров, обязательных для группы maven |
| `make aggregator` | maven | Генерация корневого aggregator pom.xml |
| `make add-maven-workflows` | — (экспериментальный) | Копирование `templates/maven/.github/` в .github/ монорепы |
| `make rewrite-scm` | — | Замена SCM секций во всех pom.xml |
| `make add-lombok-processor` | — | Добавление Lombok в maven-compiler-plugin |
| `make parent` | — | Генерация parent pom.xml и добавление ссылок в модули (экспериментальный) |
| `make bom` | — | Генерация всех BOM: module-bom и root-bom (экспериментальный) |
| `make module-bom` | — | Генерация BOM в каждом модуле монорепы (экспериментальный) |
| `make root-bom` | — | Генерация корневого bom-internal, который импортирует все BOM-ы модулей (экспериментальный) |
| `make bom-clean` | — | Удаление сгенерированных BOM и их ссылок из pom.xml (экспериментальный) |
| `make commit` | finalize | Коммит подготовленных изменений |
| `make cherry-pick-init` | finalize | Cherry-pick коммита `chore: monorepo initialization` из `main` во все ветки из `ADDITIONAL_BRANCHES`. Если на вершине `main` другой коммит, ничего не делает. Ветку, где такой коммит уже есть, пропускает |

## Требования

- **bash** (запускать в WSL или Linux)
- **git**
- **git-filter-repo** (`pip install git-filter-repo`)
- **xmlstarlet** (`apt install xmlstarlet`)

## Важно для WSL

Перед запуском конвертировать файлы в Unix-формат:
```bash
dos2unix Makefile repos.txt
```

## Конфигурация

Перед запуском необходимо создать файл конфигурации:

```bash
cp config.env.template config.env
# Отредактировать config.env
```

### Обязательные параметры

Эти параметры нужны группе maven, их проверяет `check-config`. Группам git, common и finalize они не нужны.

| Параметр | Описание | Пример |
|----------|----------|--------|
| `MONOREPO_GROUP_ID` | Maven groupId монорепы | `com.mycompany.platform` |
| `MONOREPO_ARTIFACT_ID` | Maven artifactId монорепы | `my-platform` |
| `GITHUB_ORG` | GitHub организация | `MyCompany` |
| `GITHUB_REPO` | Имя репозитория на GitHub | `my-platform-monorepo` |

### Опциональные параметры (есть значения по умолчанию)

| Параметр | Описание | Default |
|----------|----------|---------|
| `MONOREPO_VERSION` | Версия монорепы | `1.0.0-SNAPSHOT` |
| `JAVA_VERSION` | Версия Java для компиляции | `17` |
| `LOMBOK_VERSION` | Версия Lombok | `1.18.42` |
| `ADDITIONAL_BRANCHES` | Ветки, которые переносятся вместе с `main`, через пробел. `main` переносится всегда | пусто |
| `BASE_REPO_URL` | Существующий репозиторий, в ветки которого вливаются репозитории из `repos.txt`. Пустое значение — монорепа создаётся с нуля. См. «Сборка поверх существующего репозитория» | пусто |

### Вычисляемые параметры

Из `GITHUB_ORG` и `GITHUB_REPO` автоматически вычисляются:
- `GITHUB_URL` = `https://github.com/{ORG}/{REPO}`
- `GITHUB_SCM_URL` = `scm:git:https://github.com/{ORG}/{REPO}.git`
- `GITHUB_PACKAGES_URL` = `https://maven.pkg.github.com/{ORG}/{REPO}`

## Как работает

### Шаг 1: clone
1. Если задан `BASE_REPO_URL`, проверяет, что в базовом репозитории есть `main` и все ветки из `ADDITIONAL_BRANCHES`.
   Если какой-то нет — **прерывает выполнение с ошибкой** до клонирования модулей
2. Для `main` и каждой ветки из `ADDITIONAL_BRANCHES`:
   - Проверяет существование ветки в удалённом репозитории
   - Если нет `main` — **прерывает выполнение с ошибкой**. Если нет ветки из `ADDITIONAL_BRANCHES` — пишет `[WARN]` и
     пропускает её: модуля не будет в этой ветке монорепы. В конце `clone` повторяет список всех таких пропусков
   - Если `git ls-remote` завершился с ошибкой (сеть, доступ, неверный URL) — **прерывает выполнение с ошибкой**
   - Клонирует репозиторий как bare в `tmp/<repo>-<branch>.git`
   - Применяет `git filter-repo --to-subdirectory-filter` для переноса файлов в субдиректорию

### Шаг 2: merge
1. Для `main` и каждой ветки из `ADDITIONAL_BRANCHES`:
   - Без `BASE_REPO_URL`: для `main` создаёт пустую монорепу в `monorepo/`, остальные ветки создаёт как orphan branches
     (независимые истории)
   - С `BASE_REPO_URL`: клонирует базовый репозиторий в `monorepo/` и переключается на его ветку с тем же именем
   - Мёржит все уже склонированные репозитории из `tmp/` с `--allow-unrelated-histories`. Модуль, у которого этой ветки
     нет, пропускает с `[WARN]`
   - Если субдиректория модуля уже есть в ветке — **прерывает выполнение с ошибкой**

### Шаг 3: aggregator
1. Читает шаблон из `templates/maven/aggregator-pom.xml`
2. Заменяет плейсхолдеры из `config.env`:
   - `@MONOREPO_GROUP_ID@`, `@MONOREPO_ARTIFACT_ID@`, `@MONOREPO_VERSION@`
   - `@GITHUB_URL@`, `@GITHUB_SCM_URL@`, `@GITHUB_PACKAGES_URL@`
3. Генерирует секцию `<modules>` из `repos.txt` в порядке объявления
4. Создаёт корневой `pom.xml` в `monorepo/`

### Шаг 4: parent
1. Читает шаблон из `templates/maven/parent-pom.xml`
2. Создаёт `monorepo/parent/pom.xml` с:
   - `groupId`: `MONOREPO_GROUP_ID`
   - `artifactId`: `MONOREPO_ARTIFACT_ID-parent`
   - `version`: `MONOREPO_VERSION`
   - Импортирует корневой BOM (`MONOREPO_ARTIFACT_ID-bom-internal`)
   - Содержит общие properties (compiler version, encoding)
   - Содержит license информацию
3. Добавляет `parent` в корневой aggregator pom.xml (первым модулем)
4. В каждом модуле первого уровня добавляет секцию `<parent>`:
   ```xml
   <parent>
       <groupId>com.netcracker.cloud</groupId>
       <artifactId>qubership-core-java-libs-parent</artifactId>
       <version>1.0.0-SNAPSHOT</version>
       <relativePath>../parent</relativePath>
   </parent>
   ```

### Шаг 5: bom (module-bom + root-bom)

#### 5.1: module-bom
1. Для каждого модуля первого уровня:
   - Проверяет наличие BOM директории (если есть - пропускает)
   - Извлекает groupId и version из корневого pom.xml модуля
   - Сканирует все pom.xml внутри модуля и собирает координаты артефактов
2. Создаёт `<module>-bom/pom.xml` используя шаблон `templates/maven/module-bom-pom.xml`:
   - `<parent>` - ссылается на корневой pom.xml модуля
   - `<artifactId>` - `<module>-bom`
   - `<dependencyManagement>` - все артефакты модуля
   - Все версии установлены в `${project.version}`
3. Добавляет `<module>-bom` в секцию `<modules>` корневого pom.xml модуля

#### 5.2: root-bom
1. Читает шаблон из `templates/maven/root-bom-internal-pom.xml`
2. Сканирует все модули первого уровня и для каждого:
   - Если модуль уже имел свой BOM - добавляет комментарий
   - Если BOM был сгенерирован - добавляет `<dependency>` с `scope=import`
3. Создаёт `monorepo/bom-internal/pom.xml` - корневой BOM, импортирующий все BOM-ы модулей
4. Добавляет `bom-internal` в корневой aggregator pom.xml

### Шаг 6: add-licence (экспериментальный)
Таргет не входит ни в одну группу, поэтому `make all` его не запускает. Запускать вручную до `make finalize`. Если у
модуля нет какой-то ветки из `ADDITIONAL_BRANCHES`, `cherry-pick-init` в этой ветке падает с конфликтом: git считает
удалённые из модуля файлы перенесёнными в корень, а модуля в ветке нет.

1. Копирует файлы из `templates/common/licence/` в корень монорепы, если их там ещё нет (например, в базовом
   репозитории):
   - `CODE-OF-CONDUCT.md`
   - `CONTRIBUTING.md`
   - `LICENSE`
   - `SECURITY.md`
2. Удаляет эти же файлы из всех модулей первого уровня (чтобы избежать дублирования)

### Шаг 7: add-workflows и add-maven-workflows
Оба таргета экспериментальные и не входят в `make all`. `add-workflows` также запускается через `make common`.
`add-maven-workflows` запускается отдельно.

1. `add-workflows` копирует содержимое `templates/common/.github/` в `.github/` монорепы: workflows, CODEOWNERS и другие
   файлы конфигурации. Файлы, которые там уже есть, не перезаписывает
2. `add-maven-workflows` копирует туда же `templates/maven/.github/`
3. Оба таргета ничего не удаляют, а имена файлов в двух шаблонах не пересекаются, поэтому порядок их запуска не
   важен

## Плейсхолдеры в шаблонах

Все шаблоны используют плейсхолдеры вида `@PLACEHOLDER@`, которые заменяются значениями из `config.env`:

| Плейсхолдер | Источник |
|-------------|----------|
| `@MONOREPO_GROUP_ID@` | `MONOREPO_GROUP_ID` |
| `@MONOREPO_ARTIFACT_ID@` | `MONOREPO_ARTIFACT_ID` |
| `@MONOREPO_VERSION@` | `MONOREPO_VERSION` |
| `@GITHUB_ORG@` | `GITHUB_ORG` |
| `@GITHUB_URL@` | Вычисляется |
| `@GITHUB_SCM_URL@` | Вычисляется |
| `@GITHUB_PACKAGES_URL@` | Вычисляется |
| `@JAVA_VERSION@` | `JAVA_VERSION` |
| `@LOMBOK_VERSION@` | `LOMBOK_VERSION` |
| `@MODULES@` | Генерируется из `repos.txt` |
| `@DEPENDENCIES@` | Генерируется динамически |
| `@PROPERTIES@` | Генерируется динамически |

## Особенности генерации Aggregator

- Использует шаблон из `templates/maven/aggregator-pom.xml`
- Корневой `pom.xml` создается только если его еще нет
- Модули добавляются в том же порядке, что и в `repos.txt`
- XML экранируется автоматически через функцию `xml_escape`

## Особенности генерации Parent

- Использует шаблон из `templates/maven/parent-pom.xml`
- Создаётся в `monorepo/parent/pom.xml`
- ArtifactId: `MONOREPO_ARTIFACT_ID-parent`
- Импортирует корневой BOM для централизованного управления зависимостями
- Содержит общие properties для всех модулей (Java version, encoding)
- Автоматически добавляется в корневой aggregator как первый модуль
- Все модули первого уровня получают ссылку на parent через `<parent>` секцию
- Пропускает специальные директории (`.git`, `parent`, `bom-internal`)
- Если модуль уже имеет parent - не перезаписывает

## Особенности генерации BOM

**BOM для модулей:**
- Использует шаблон из `templates/maven/module-bom-pom.xml`
- BOM генерируется отдельно для каждого модуля первого уровня
- Упрощенная структура: `<module-name>/<module-name>-bom-all/pom.xml` (один файл)
- ArtifactId: `<module-name>-bom-all`
- Parent: ссылается на корневой pom.xml модуля (`<module-name>`)
- Если в модуле уже есть BOM (директория оканчивающаяся на "-bom" или с именем "bom"), BOM не генерируется
- Все версии в BOM ссылаются на `${project.version}` родительского модуля
- BOM автоматически добавляется в секцию `<modules>` корневого pom.xml модуля
- При редактировании существующих pom.xml сохраняется оригинальное форматирование и пустые строки

**Корневой BOM:**
- Использует шаблон из `templates/maven/root-bom-internal-pom.xml`
- Создаётся в `monorepo/bom-internal/pom.xml`
- Версии ВСЕХ модулей выносятся в секцию `<properties>` с именами `<module-name.version>`
- Импортирует BOM-ы через `<scope>import</scope>`, используя properties для версий:
  - **Сгенерированные BOM** - всегда импортируются
  - **Существующие BOM** - импортируются если:
    - В модуле найдена ровно одна BOM директория (оканчивается на "-bom" или имеет имя "bom")
    - В найденной BOM директории нет поддиректорий (файлы типа README допустимы)
    - BOM pom.xml содержит валидные координаты (groupId, artifactId)
  - **Пропускаются** (добавляется только комментарий) если:
    - В модуле несколько BOM директорий
    - BOM директория содержит поддиректории
    - Координаты BOM не найдены или pom.xml отсутствует
- Автоматически добавляется в корневой aggregator pom.xml
- Позволяет централизованно управлять всеми зависимостями монорепы
- Пример property: `<core-utils.version>1.0.0-SNAPSHOT</core-utils.version>`

## Сборка поверх существующего репозитория

Если задан `BASE_REPO_URL`, `make git` не создаёт пустую монорепу, а клонирует этот репозиторий и вливает модули из
`repos.txt` в его `main` и в каждую ветку из `ADDITIONAL_BRANCHES`. История базового репозитория сохраняется, его URL
остаётся remote `origin` монорепы.

- В базовом репозитории должны быть `main` и все ветки из `ADDITIONAL_BRANCHES`. Иначе `clone` останавливается до
  клонирования модулей: `[ERROR] Branch <branch> not found in base repository <url>`.
- Субдиректории из `repos.txt` не должно быть в базовом репозитории. Иначе `merge` останавливается:
  `[ERROR] /<subdir> already exists in <branch>, cannot merge <repo> into it`. Та же проверка останавливает и две
  строки `repos.txt` с одной субдиректорией, с `BASE_REPO_URL` и без него.
- Экспериментальная группа common сохраняет `.gitignore` и файлы в `.github/`, которые уже есть в базовом репозитории, и добавляет только
  недостающие. Экспериментальный `add-licence` так же сохраняет лицензионные файлы в корне, а дубликаты удаляет только
  из влитых субдиректорий: директории, которые уже были в базовом репозитории, он не трогает.
- Экспериментальная группа common смотрит только на `main`, а `cherry-pick-init` переносит её коммит в остальные ветки. Если в ветке из
  `ADDITIONAL_BRANCHES` такой файл есть, а в `main` нет, cherry-pick даёт конфликт и `make finalize` останавливается.
- Группа maven рассчитана на новую монорепу. `aggregator` не меняет существующий корневой `pom.xml`, поэтому влитые
  модули в него не попадают. Экспериментальный `add-maven-workflows` перезаписывает одноимённые файлы в `.github/`.
- `cherry-pick-init` ищет коммит инициализации только среди коммитов, добавленных поверх ветки базового репозитория.
  Поэтому если базовый репозиторий сам был собран Many2Mono, его старый коммит инициализации не мешает переносу нового.

PR из результата в базовый репозиторий нужно мержить merge-коммитом: squash сожмёт перенесённую историю в один коммит.

## Поддержка LTS веток

Для переноса LTS веток из исходных репозиториев в монорепу:

1. **Настройка в config.env:**
   ```bash
   ADDITIONAL_BRANCHES=lts/25.3 lts/25.4
   ```

2. **Запуск:**
   ```bash
   make all
   ```

3. **Результат:**
   - Создаётся монорепа с несколькими ветками
   - Каждая ветка содержит все модули в соответствующем состоянии
   - Без `BASE_REPO_URL` ветки являются независимыми историями (orphan branches), и `git log --all --graph`
     показывает отдельные деревья для каждой ветки. С `BASE_REPO_URL` каждая ветка продолжает одноимённую ветку
     базового репозитория

4. **Проверка:**
   ```bash
   cd monorepo
   git branch -a          # Список всех веток
   git checkout lts/25.3  # Переключение на LTS ветку
   ```

**Важно:** Все репозитории должны иметь `main`, иначе процесс прервётся с ошибкой. Если у репозитория нет ветки из
`ADDITIONAL_BRANCHES`, его модуль не попадает в эту ветку монорепы, а `clone` пишет `[WARN]` с именем ветки и модуля.
Базовый репозиторий из `BASE_REPO_URL` обязан иметь все ветки: в них вливаются остальные модули.

---

## TODO / Возможные улучшения

- [x] Генерация GitHub workflows (.github/workflows/) - реализовано через `make add-workflows`
- [x] Генерация .gitignore для монорепы - реализовано через `make add-gitignore`
- [x] Сделать файл со всеми properties - реализовано через `config.env.template`
- [x] Сделать общий таргет для запуска всех остальных - `make all` обновлён
- [x] Выделить BOM-таргеты отдельно - помечены как EXPERIMENTAL в Makefile
- [ ] Удаление .github из модулей (аналогично add-licence)
- [ ] Сделать таргет для пуша в remote
- [ ] Параллельное клонирование репозиториев
- [ ] Опциональное удаление tmp/ после успешного clone
