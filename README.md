## Описание проекта

Автоматизация развертывания серверной инфраструктуры с помощью Ansible

## Автоматизируем 

- Базовая настройка всех серверров (пользователь, SSH)
- Установка пакетов (Nginx + PHP)
- Установка PostgreSQL
- Установка файлового серврера Samba
- Установка Terraform 

## Структура проекта

/home/andko5/ansible-public/
├── ansible.cfg
├── host_vars
│   ├── 192.168.1.10.yml
│   ├── 192.168.1.11.yml
│   ├── 192.168.1.12.yml
│   ├── 192.168.1.13.yml
│   └── 192.168.1.14.yml
├── inventory
├── README.md
├── roles
│   ├── base
│   │   ├── files
│   │   │   └── sudoer_ansible_admin
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── tasks
│   │   │   └── main.yml
│   │   └── templates
│   │       ├── sshd_config_centos.j2
│   │       └── sshd_config_ubuntu.j2
│   ├── db_servers
│   │   └── tasks
│   │       └── main.yml
│   ├── file_servers
│   │   └── tasks
│   │       └── main.yml
│   ├── web_servers
│   │   ├── files
│   │   │   └── default_site.html
│   │   ├── handlers
│   │   │   └── main.yml
│   │   └── tasks
│   │       └── main.yml
│   └── workstations
│       └── tasks
│           └── main.yml
└── site.yml

18 directories, 20 files
