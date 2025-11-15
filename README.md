# Ansible Role: iptables

![Ansible](https://img.shields.io/badge/ansible-%231A1918.svg?style=for-the-badge&logo=ansible&logoColor=white)
![IPTables](https://img.shields.io/badge/iptables-%2300599C.svg?style=for-the-badge&logo=linux&logoColor=white)

## Описание

Ansible роль для настройки и управления iptables/ip6tables правилами на Linux системах. Роль генерирует скрипт применения правил и systemd сервис для автоматического применения правил при загрузке системы.

## Возможности

- Настройка iptables и ip6tables правил
- Поддержка комментариев к правилам для удобства управления
- Автоматическое создание systemd сервиса
- Гибкая конфигурация через переменные Ansible
- Поддержка любых iptables параметров и цепочек

## Структура файлов
```
roles/iptables/
├── defaults/
│ └── main.yml
├── templates/
│ ├── iptables.rules.j2
│ └── iptables.unit.j2
└── tasks/
└── main.yml
```
## Основные переменные

```yaml
iptables_rules:
  - name: "Allow SSH from trusted IPs for IPv4"
    IPv6: false
    rules:
      - "-A INPUT"
      - "-p tcp"
      - "-s 192.168.1.0/24"
      - "--dport 22"
      - "-j ACCEPT"

  - name: "Allow SSH from trusted IPs for IPv6"
    IPv6: true
    rules:
      - "-A INPUT"
      - "-p tcp"
      - "-s 2001:db8::/32"
      - "--dport 22"
      - "-j ACCEPT"

  - name: "Allow HTTP and HTTPS"
    rules:
      - "-A INPUT"
      - "-p tcp"
      - "-m multiport"
      - "--dports 80,443"
      - "-j ACCEPT"

  - name: "Default drop policy"
    rules:
      - "-P INPUT"
      - "DROP"
```

    name - Описательное имя правила (обязательно)

    IPv6 - Булево значение, определяет использовать ли ip6tables (true) или iptables (false/не указано)

    rules - Список параметров iptables/ip6tables

## Systemd сервис

Роль автоматически создает и настраивает systemd сервис для управления правилами iptables.
Создаваемые файлы:

    /etc/iptables.rules.sh - исполняемый скрипт с правилами

    /etc/systemd/system/iptables-rules.service - systemd сервис

    /etc/systemd/system/multi-user.target.wants/iptables-rules.service - симлинк для автозагрузки

## Управление сервисом

```bash
sudo systemctl start iptables-rules
sudo systemctl status iptables-rules
sudo systemctl enable iptables-rules
sudo systemctl restart iptables-rules
sudo journalctl -u iptables-rules -f
```
## Особенности сервиса

    Type=oneshot - сервис выполняется один раз при запуске

    RemainAfterExit=yes - система считает сервис активным после выполнения

    After=network.target - гарантирует запуск после поднятия сети

    WantedBy=multi-user.target - интегрируется в стандартный процесс загрузки

## Пример конфигурации

```yaml
iptables_rules:
  - name: "Allow loopback interface"
    rules: ["-A INPUT -i lo -j ACCEPT"]

  - name: "Allow established connections"
    rules: ["-A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT"]

  - name: "Allow SSH IPv4"
    rules: ["-A INPUT -p tcp --dport 22 -j ACCEPT"]

  - name: "Allow SSH IPv6"
    IPv6: true
    rules: ["-A INPUT -p tcp --dport 22 -j ACCEPT"]

  - name: "Allow HTTP/HTTPS"
    rules: ["-A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT"]

  - name: "Default drop policy"
    rules: ["-P INPUT DROP"]
```

## Диагностика проблем

```bash
sudo bash -n /etc/iptables.rules.sh
sudo bash -x /etc/iptables.rules.sh
sudo journalctl -u iptables-rules -n 50
```
## Лицензия

MIT License - смотри файл LICENSE для получения полной информации.