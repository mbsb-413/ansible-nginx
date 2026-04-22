# Ansible + Nginx

Практическая работа по автоматизации деплоя и конфигурации Nginx с помощью Ansible.  

## Стек

- Ansible (запуск из Docker-контейнера на базе `oraclelinux:9`)
- Nginx (коллекция `nginxinc.nginx_core`)
- SSH-аутентификация по ключу

## Что сделано

- Установка и базовая конфигурация Nginx через Ansible-плейбук
- Настройка виртуальных хостов (NamedBased)
- Jinja2-шаблоны для генерации HTML-страниц с переменными
- Reverse proxy с балансировкой нагрузки между двумя upstream-серверами
- Кастомный плейбук: проксирующий + проксируемый виртуальный хост
- Раздельные файлы логов для каждого хоста

## Структура репозитория

```
ansible-nginx-lab/
├── inventory                        # Адрес целевого хоста
├── playbooks/
│   ├── deploy-nginx.yml             # Установка Nginx
│   ├── deploy-nginx-web-server.yml  # Nginx + виртуальные хосты + Jinja2
│   ├── deploy-nginx-proxy.yml       # Nginx reverse proxy с балансировкой
│   └── deploy-nginx-proxy-custom.yml# Кастомный: proxy + proxied хосты
├── templates/
│   ├── mypage.html.j2               # Шаблон страницы приветствия
│   └── index.html.j2                # Шаблон главной страницы
└── README.md
```

## Как запустить

### 1. Подготовка

Установить Ansible и зависимости, добавить коллекцию:

```bash
ansible-galaxy collection install nginxinc.nginx_core
```

### 2. SSH-аутентификация

```bash
# Генерация ключа
ssh-keygen -t ed25519

# Копирование ключа на целевой хост
ssh-copy-id <user>@<host>

# Отключение пароля для sudo (добавить в /etc/sudoers)
# <user> ALL=(ALL) NOPASSWD: ALL
```

### 3. Запуск плейбуков

```bash
# Установка Nginx
ansible-playbook -i inventory playbooks/deploy-nginx.yml -b

# Nginx + виртуальные хосты
ansible-playbook -i inventory playbooks/deploy-nginx-web-server.yml -b

# Reverse proxy с балансировкой
ansible-playbook -i inventory playbooks/deploy-nginx-proxy.yml -b

# Кастомная конфигурация proxy + proxied
ansible-playbook -i inventory playbooks/deploy-nginx-proxy-custom.yml -b
```

### 4. Запуск Ansible из Docker-контейнера

```bash
# Запуск контейнера
sudo docker run --name ansible -v ~/.ansible/collections:/root/.ansible/collections \
  -it oraclelinux:9 bash

# Копирование SSH-ключей в контейнер
sudo docker cp ~/.ssh ansible:/root/.ssh

# Внутри контейнера — настройка прав и конфига SSH
chown -R root:root /root/.ssh
echo 'user <username>' > /root/.ssh/config

# Установка Ansible внутри контейнера
dnf install oracle-epel-release-el9 -y
dnf install ansible -y
```
