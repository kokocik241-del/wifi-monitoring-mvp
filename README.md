   # Wi-Fi под контролем — MVP

   Система проактивного мониторинга корпоративной Wi-Fi сети на базе Raspberry Pi + TIG-стек.

   ## Структура проекта

   - `ansible/` — плейбуки для развёртывания зондов на Raspberry Pi
   - `bot/` — Telegram-бот для приёма жалоб от сотрудников
   - `grafana/dashboards/` — дашборды и тепловая карта покрытия

   ## Стек технологий

   - Raspberry Pi 4 + Raspberry Pi OS
   - Telegraf + InfluxDB + Grafana (TIG-стек)
   - Python 3.11 + python-telegram-bot
   - Docker + docker-compose + Ansible

   ## Запуск

   1. Развернуть InfluxDB и Grafana: `docker-compose up -d`
   2. Настроить зонды через Ansible: `ansible-playbook ansible/deploy.yml`
   3. Запустить бота: `python bot/main.py`
