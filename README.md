# Ansible Infrastructure Playbook

Репозиторий для настройки трёх серверов:

| Группа | Сервер  | Роль         | Назначение                     |
|--------|---------|--------------|--------------------------------|
| `ntp`  | ntp01   | `chrony`     | NTP-сервер (chrony)            |
| `app`  | app01   | `nginx`      | Веб-сервер (nginx + index.html)|
| `db`   | db01    | `postgresql` | СУБД PostgreSQL 13.23          |

## Структура проекта

```
ansible-repo/
├── ansible.cfg
├── .ansible-lint
├── requirements.yml
├── site.yml                    # Главный playbook
├── inventory/
│   └── hosts.yml               # YAML inventory с группами
├── group_vars/
│   ├── all/main.yml            # Переменные для всех хостов
│   ├── ntp/main.yml
│   ├── app/main.yml
│   └── db/main.yml
├── host_vars/                  # Опциональные host-level переменные
└── roles/
    ├── chrony/                 # NTP через chrony
    ├── nginx/                  # Web-сервер + Jinja2 index.html
    └── postgresql/             # PostgreSQL 13.23
```

## Быстрый старт

```bash
# 1. Установить зависимости
ansible-galaxy install -r requirements.yml

# 2. Проверить inventory
ansible-inventory -i inventory/hosts.yml --list

# 3. Dry-run (check mode)
ansible-playbook site.yml --check

# 4. Применить все роли
ansible-playbook site.yml

# 5. Только конкретная роль по тегу
ansible-playbook site.yml --tags chrony
ansible-playbook site.yml --tags nginx
ansible-playbook site.yml --tags postgresql

# 6. Lint
ansible-lint site.yml
```

## Теги

| Тег          | Что запускает                       |
|--------------|-------------------------------------|
| `chrony`     | Все задачи роли chrony              |
| `nginx`      | Все задачи роли nginx               |
| `postgresql` | Все задачи роли postgresql          |
| `install`    | Только установку пакетов            |
| `configure`  | Только конфигурирование             |
| `service`    | Только управление сервисами         |
| `verify`     | Только проверки после деплоя        |
| `debug`      | Debug-вывод (nginx summary)         |

## Требования

- Ansible >= 2.14
- Python >= 3.9
- Целевые хосты: RHEL / Rocky Linux / AlmaLinux 8 или 9
- SSH-доступ с sudo для пользователя `ansible`
