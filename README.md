<img src="./assets/header.svg" width="100%" alt="Константин Дьяков — Go Backend Developer, @leedcee" />

<p align="center">
  <a href="https://t.me/leedcee"><b>Telegram</b></a>　·　<a href="mailto:i.waytodied.i@gmail.com"><b>Почта</b></a>　·　<a href="https://github.com/leedcee/leedcee/blob/main/assets/resume.pdf"><b>Резюме ↗</b></a>
</p>

Пишу бэкенд на **Go** и учусь в СамГТУ. Больше всего меня интересует, что происходит с запросом при сбое. Как доставить заказ, если ресторан временно недоступен? Как понять, почему сайт открывается у всех, кроме тебя?

**Ищу стажировку или junior-позицию в Go-разработке.**

### Избранные проекты

<table>
<tr>
<td align="center" valign="top" width="16%"><a href="https://github.com/leedcee/restaurant-delivery-microservices"><img width="74" src="./assets/order.svg" alt="🍽️" /></a></td>
<td width="84%">
<strong><a href="https://github.com/leedcee/restaurant-delivery-microservices">Restaurant Delivery Platform</a></strong> · сервис доставки еды
<p>В дипломном проекте я объединил создание заказа, списание остатков и запись события в одну транзакцию PostgreSQL. Если ресторан не отвечает, фоновый обработчик повторяет отправку с увеличивающимися интервалами.</p>
<a href="https://github.com/leedcee/restaurant-delivery-microservices/blob/main/docs/rendered/order-sequence.svg">Путь заказа ↗</a>　<a href="https://github.com/leedcee/restaurant-delivery-microservices/blob/main/api/openapi.yaml">OpenAPI ↗</a>
</td>
</tr>
<tr>
<td align="center" valign="top"><a href="https://github.com/leedcee/uplinkwatch"><img width="74" src="./assets/signal.svg" alt="📡" /></a></td>
<td>
<strong><a href="https://github.com/leedcee/uplinkwatch">UplinkWatch</a></strong> · диагностика доступности сайтов
<p>Написал монитор, который проверяет сайт прямо с компьютера пользователя под Windows. На панели видно, где оборвалось соединение и совпадает ли содержимое страницы с ожидаемым.</p>
<code>DNS → TCP → TLS → HTTP → Content</code>
<p><a href="https://github.com/leedcee/uplinkwatch/blob/main/docs/images/local-dashboard.png">Панель мониторинга ↗</a>　<a href="https://github.com/leedcee/uplinkwatch/releases">Релизы ↗</a></p>
</td>
</tr>
</table>

### Инструменты

**Бэкенд**　Go · chi · pgx · PostgreSQL · ClickHouse · REST · SSE<br>
**Наблюдаемость**　OpenTelemetry · Prometheus · Grafana · Loki · Tempo<br>
**Сборка и тесты**　Docker · Linux · GitHub Actions · Playwright

<details>
<summary>Что проверяю перед релизом</summary>

- Что произойдёт, если два покупателя одновременно закажут последнюю порцию?
- Получит ли клиент пропущенные события после переподключения к SSE?
- Можно ли восстановить базу из резервной копии и проверить целостность данных?

[Документация платформы доставки](https://github.com/leedcee/restaurant-delivery-microservices/tree/main/docs) · [Инструкции по устранению сбоев в UplinkWatch](https://github.com/leedcee/uplinkwatch/tree/main/docs/runbooks)

</details>
