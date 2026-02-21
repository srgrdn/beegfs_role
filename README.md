# BeeGFS 8.2 Ansible Role

## Что делает роль

Роль разворачивает **BeeGFS 8.2** кластер в порядке, подходящем для первого запуска и повторных (идемпотентных) прогонов.

| Шаг | Файл | Действие |
|-----|------|---------|
| 1 | `01-repo.yml` | Добавляет APT-репозиторий BeeGFS (GPG-ключ, sources.list), при необходимости обновляет кэш. |
| 2 | `02-packages.yml` | Ставит пакеты по ролям: mgmtd, meta, storage, client (beegfs-tools/utils — опционально, ошибка игнорируется). |
| 3 | `03-storage-disk.yml` | Для узлов с mgmtd/meta/storage: проверяет диск `beegfs_storage_disk`, при необходимости создаёт раздел и XFS, монтирует в `/data`, создаёт каталоги `beegfs_storage_dir`, `beegfs_meta_dir`, `beegfs_mgmtd_dir`. Если раздел уже есть или диск занят — разметку не трогает. |
| 4 | `04-auth.yml` | Создаёт `connauthfile` на первом mgmtd-узле, забирает его на control node, копирует на остальные узлы (через контроллер, без SSH между узлами). |
| 5 | `05-mgmtd.yml` | Выкладывает TOML-конфиг mgmtd, при первом запуске инициализирует БД (`beegfs-mgmtd --init`). |
| 6 | `06-meta.yml` | Запускает `beegfs-setup-meta` при необходимости, убирает `[general]`, прописывает connAuthFile, отключает connDisableAuthentication (setup-скрипт выставляет его в `true` по умолчанию). |
| 7 | `07-storage.yml` | При необходимости очищает storage-директорию и конфиг (по флагу `beegfs_storage_force_empty_init`), создаёт/обновляет конфиг storage, запускает `beegfs-setup-storage`, убирает `[general]`, выставляет connAuthFile, connDisableAuthentication=false, storeAllowFirstRunInit, storeStorageDirectory, sysMgmtdHost. |
| 8 | `08-client.yml` | Запускает `beegfs-setup-client`, убирает `[general]`, настраивает connAuthFile, connDisableAuthentication=false, sanity check, connCommRetrySecs, `beegfs-mounts.conf`, подготавливает точку монтирования `/mnt/beegfs`. |
| 9 | `09-services.yml` | Включает и запускает сервисы по порядку: mgmtd → ожидание порта mgmtd → meta → storage (с проверкой активности и диагностикой) → client; паузы выполняются только при первом старте сервиса (`changed`); затем явная попытка mount, если точка ещё не смонтирована. |

Роли узлов задаются через **группы** в inventory: `mgmtd`, `meta`, `storage`, `clients`. Один хост может входить в несколько групп.

---

## В каком состоянии должны быть ВМ

### Обязательно

- **ОС**: Ubuntu (репозиторий по умолчанию под `noble`; для других дистрибутивов переопределить `beegfs_apt_codename`).
- **Доступ**: с control node по SSH под пользователем с правами sudo (в inventory задаётся `ansible_user`, ключ и т.п.).
- **Сеть**: все узлы и control node должны разрешать обмен с хостом mgmtd по нужным портам (в т.ч. 8008 для mgmtd).
- **Inventory**: группы `mgmtd`, `meta`, `storage`, `clients` заданы; у узлов указан `ansible_host` (IP или hostname), совпадающий с тем, что будет в `beegfs_mgmt_host` для mgmtd-узла.

### Для узлов с ролями mgmtd / meta / storage

- **Диск под данные** (по умолчанию `beegfs_storage_disk: "/dev/sdb"`):
  - либо **пустой** (без таблицы разделов или без смонтированных разделов) — роль создаст раздел, XFS и смонтирует в `/data`;
  - либо **уже с разделом** (например, `/dev/sdb1`) и при необходимости уже смонтированным в `/data` — роль не будет переразмечать диск, только проверит наличие `/data` и каталогов `beegfs_*_dir`.
- Если отдельного диска нет и `/data` не нужен с отдельного тома — можно переопределить пути (например, `beegfs_storage_dir`, `beegfs_meta_dir`, `beegfs_mgmtd_dir`) на каталоги на корневой ФС; тогда **не** задавать на этих хостах диск, который должен использоваться как `beegfs_storage_disk`, чтобы блок «разметка/монтирование диска» по сути не выполнялся (логика завязана на наличие диска и разделов).

### Переменные, которые нужно задать/проверить

- **beegfs_mgmt_host** — IP или hostname узла с mgmtd (должен быть достижим со всех узлов кластера). В defaults: `192.168.0.100`.
- **beegfs_storage_disk** — устройство для данных (по умолчанию `/dev/sdb`). На NVMe — например `/dev/nvme0n1`.
- **beegfs_apt_codename** — коднейм дистрибутива для репозитория (по умолчанию `noble`).
- Опционально **beegfs_storage_force_empty_init** в host_vars для узла storage — однократная полная очистка storage-директории и конфига (см. ниже).

---

## Логика установки BeeGFS: где возможны проблемы

### 1. Порядок шагов

Порядок в `main.yml` соответствует рекомендациям BeeGFS: репозиторий → пакеты → диск/каталоги → auth → mgmtd → meta → storage → client → сервисы и mount. Нарушений общей логики нет.

### 2. Диск и раздел (03-storage-disk.yml)

- Роль использует один диск (`beegfs_storage_disk`) для всех серверных ролей на узле (mgmtd, meta, storage). Для теста/небольшого кластера это нормально.
- Если диск уже имеет разделы или `parted` считает их «занятыми», создание новой таблицы разделов **пропускается** — переразметки занятого диска нет.
- Создание `/data` выполняется только на узлах с серверными ролями (mgmtd/meta/storage), client-only ноды не затрагиваются.
- Если раздел не найден, XFS не создаётся и монтирование в `/data` не выполняется, но каталоги `beegfs_*_dir` создаются по заданным путям. Нужно следить, чтобы они указывали на пригодные пути.

**Рекомендация:** для продакшена задавать отдельные диски/пути под storage/meta/mgmtd при необходимости.

### 3. Auth-файл (04-auth.yml)

- Генерация на mgmtd, раздача через control node — логика корректна, не требует SSH между узлами.

### 4. Storage (07-storage.yml)

- **Два места создания каталога storage:** в `03-storage-disk.yml` создаётся `beegfs_storage_dir`, в `07-storage.yml` он же создаётся после возможного wipe. Это не противоречие: 07 пересоздаёт каталог только после явной очистки по флагу.
- **beegfs_storage_force_empty_init:** при `true` для хоста удаляются `beegfs_storage_dir` и строка `storeStorageDirectory` в конфиге; затем конфиг и каталог создаются заново, вызывается `beegfs-setup-storage -f`. Использовать только для «переинициализации» одного узла (например, после смены диска или UUID). После успешного прогона флаг нужно выставить обратно в `false`, иначе при каждом запуске будет очистка.
- Конфиг storage в BeeGFS 8 приводится к плоскому виду (удаление `[general]`), дописываются storeStorageDirectory, sysMgmtdHost, connAuthFile, storeAllowFirstRunInit — согласовано с форматом BeeGFS 8.

### 5. Клиент и монтирование (08-client.yml, 09-services.yml)

- Конфиги `beegfs-meta.conf`, `beegfs-client.conf` и `beegfs-storage.conf` приводятся к плоскому формату BeeGFS 8 (секция `[general]` удаляется перед правкой параметров).
- Подготовка `/mnt/beegfs`: umount при необходимости, создание каталога — задача идемпотентна (`changed_when: false`).
- Явный `mount -t beegfs ...` после старта сервиса добавлен как запасной вариант; если сервис сам монтирует по `beegfs-mounts.conf`, повторный mount не выполняется (проверка через `/proc/mounts` перед mount — `mountpoint -q` с BeeGFS не работает).
- Паузы после старта storage и client срабатывают **только при первом запуске** сервиса (когда задача `state: started` вернула `changed`); при повторных прогонах ожидания нет.

### 6. Идемпотентность

- Репозиторий, пакеты, конфиги, сервисы — полностью идемпотентны (проверки, `creates`, `lineinfile`, `state: started`).
- Рестарты сервисов происходят **только через handlers** при изменении конфига — не при каждом прогоне плейбука.
- Не идемпотентны по замыслу: однократный wipe при `beegfs_storage_force_empty_init: true` и первая инициализация БД mgmtd (защищена `creates`).

### 7. connDisableAuthentication (важно)

Команды `beegfs-setup-meta`, `beegfs-setup-storage`, `beegfs-setup-client` автоматически выставляют `connDisableAuthentication=true` в конфигах. Это отключает отправку auth-токена, из-за чего mgmtd (с `auth-disable = false`) отклоняет все соединения с ошибкой `Stream is not authenticated`. Роль явно выставляет `connDisableAuthentication = false` во всех трёх конфигах после их инициализации.

---

## Безопасность

- **`.beegfs_connauthfile_<mgmtd_host>`** — транзитный файл на control node, содержит общий секретный ключ кластера. Создаётся автоматически при `fetch` из mgmtd. Права `600` выставляются ролью автоматически. Файл добавлен в `.gitignore` — **не должен попадать в git**.
- Если файл уже был добавлен в git-индекс: `git rm --cached .beegfs_connauthfile_*`

---

## Запуск роли

1. Подготовить inventory (группы mgmtd, meta, storage, clients), проверить доступ по SSH и наличие диска (или переопределить пути).
2. При необходимости задать переменные в `group_vars`/`host_vars` (например, `beegfs_mgmt_host`, `beegfs_storage_disk`, `beegfs_apt_codename`).
3. Запустить плейбук с ролью:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

4. Проверка после деплоя:

```bash
ansible-playbook -i inventory.ini playbook-verify.yml
```

Подробные сценарии ручной проверки и тестирования — в **[TESTING.md](TESTING.md)**.

---

## Выключение кластера

Порядок остановки — обратный запуску: **client → storage → meta → mgmtd**, затем ВМ.

```bash
ansible all -i inventory.ini -b -m shell -a "
  systemctl stop beegfs-client
  systemctl stop beegfs-storage
  systemctl stop beegfs-meta
  systemctl stop beegfs-mgmtd
"
ansible all -i inventory.ini -b -m shell -a "shutdown -h now"
```

При следующем запуске ВМ все сервисы поднимутся автоматически (systemd `enabled`), `/mnt/beegfs` смонтируется сервисом beegfs-client.

---

## Кратко: требования к ВМ

| Требование | Описание |
|------------|----------|
| ОС | Ubuntu (по умолчанию noble), или другой дистрибутив с подходящим `beegfs_apt_codename`. |
| SSH/sudo | С control node под пользователем с sudo без пароля (или с паролем через become). |
| Сеть | Узлы и control node видят хост mgmtd (IP/hostname из `beegfs_mgmt_host`). |
| Inventory | Группы `mgmtd`, `meta`, `storage`, `clients`; у узлов указан `ansible_host`. |
| Диск (для mgmtd/meta/storage) | Либо `beegfs_storage_disk` присутствует и при необходимости пустой/готов под раздел и `/data`, либо пути `beegfs_*_dir` заданы так, чтобы не зависеть от этого диска. |

Логика установки BeeGFS в роли соответствует рекомендациям BeeGFS 8.2, роль идемпотентна.
