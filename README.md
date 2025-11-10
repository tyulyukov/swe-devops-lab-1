# Docker Workshop - Flask + Redis Application

## Мета
Практичне заняття з роботи з Dockerfile та Docker Compose для запуску багатосервісного застосунку (Flask + Redis).

## Запуск

```bash
docker compose up --build
```

Застосунок доступний за адресою: http://localhost:5005

## Результати

Працюючий застосунок Flask + Redis у Docker Compose з коректним підрахунком переглядів:

![Screenshot 1](assets/screenshot-1.png)
![Screenshot 2](assets/screenshot-2.png)

## Висновки

- Успішно створено Dockerfile з усіма необхідними директивами  
- Налаштовано багатосервісний застосунок через Docker Compose  
- Реалізовано взаємодію між Flask та Redis контейнерами  
- Перевірено роботу лічильника переглядів  
- Застосунок коректно працює та збільшує лічильник при кожному оновленні сторінки

