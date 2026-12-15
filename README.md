# Docker. Часть 2 — Сакеллари Сергей Владимирович

## Задание 1

Напишите ответ в свободной форме, не больше одного абзаца текста.

**Решение 1**

Docker Compose — это инструмент для описания многоконтейнерных приложений в одном YAML-файле. Он позволяет задать все сервисы (Prometheus, Grafana, Pushgateway, Alertmanager), их сети, тома и порядок запуска, а затем поднять весь стек одной командой `docker compose up -d`. Лично мне это упрощает жизнь тем, что не нужно помнить десятки флагов `docker run` для каждого контейнера, а конфигурация хранится в файле, который можно версионировать в Git и легко переносить между средами.

## Задание 2

Создайте файл docker-compose.yml и внесите туда первичные настройки: version; services; volumes; networks. Используйте подсеть 10.5.0.0/16. Ваша подсеть должна называться: `<ваши фамилия и инициалы>-my-netology-hw`.

**Решение 2**

Создан файл `docker-compose.yml`:

```yaml
services: {}

volumes: {}

networks:
  sakellari-sv-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```

## Задание 3

Создайте конфигурацию docker-compose для Prometheus с именем контейнера `<ваши фамилия и инициалы>-netology-prometheus`. Добавьте необходимые тома с данными и конфигурацией. Обеспечьте внешний доступ к порту 9090.

**Решение 3**

Добавлен сервис `prometheus`:

```yaml
  prometheus:
    image: prom/prometheus:latest
    container_name: sakellari-sv-netology-prometheus
    volumes:
      - ./prometheus:/etc/prometheus
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    networks:
      - sakellari-sv-my-netology-hw
    restart: unless-stopped
```

Создан `prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "pushgateway"
    honor_labels: true
    static_configs:
      - targets: ["pushgateway:9091"]
```

## Задание 4

Создайте конфигурацию docker-compose для Pushgateway с именем контейнера `<ваши фамилия и инициалы>-netology-pushgateway`. Обеспечьте внешний доступ к порту 9091.

**Решение 4**

Добавлен сервис `pushgateway`:

```yaml
  pushgateway:
    image: prom/pushgateway:latest
    container_name: sakellari-sv-netology-pushgateway
    ports:
      - "9091:9091"
    networks:
      - sakellari-sv-my-netology-hw
    restart: unless-stopped
```

## Задание 5

Создайте конфигурацию docker-compose для Grafana с именем контейнера `<ваши фамилия и инициалы>-netology-grafana`. Добавьте тома с данными и конфигурацией. Добавьте переменную окружения с путём до файла с кастомными настройками. Обеспечьте внешний доступ к порту 3000 с порта 80 докер-сервера.

**Решение 5**

Создан `grafana/custom.ini`:

```ini
[security]
admin_user = sakellari-sv
admin_password = netology
```

Добавлен сервис `grafana`:

```yaml
  grafana:
    image: grafana/grafana:latest
    container_name: sakellari-sv-netology-grafana
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/custom.ini
    ports:
      - "80:3000"
    volumes:
      - ./grafana:/etc/grafana
      - grafana_data:/var/lib/grafana
    networks:
      - sakellari-sv-my-netology-hw
    restart: unless-stopped
    depends_on:
      - prometheus
```

## Задание 6

Настройте поочерёдность запуска контейнеров. Настройте режимы перезапуска. Настройте использование контейнерами одной сети. Запустите сценарий в detached режиме.

**Решение 6**

- `depends_on` настроен: `grafana` зависит от `prometheus`, `prometheus` — от `pushgateway`.
- `restart: unless-stopped` для всех сервисов.
- Все сервисы в сети `sakellari-sv-my-netology-hw`.
- Запуск: `docker compose up -d`.

Скриншот `docker ps`: `zadanie6.png`.

## Задание 7

Выполните запрос в Pushgateway для помещения метрики `<ваши фамилия и инициалы>` со значением 5. Залогиньтесь в Grafana. Создайте Data Source Prometheus. Создайте график на основе метрики.

**Решение 7**

```bash
echo "sakellari_sv 5" | curl --data-binary @- http://localhost:9091/metrics/job/netology
```

Data Source: `http://prometheus:9090`.

График: `skrin-grafana.png`.

## Задание 8

Остановите и удалите все контейнеры одной командой.

**Решение 8**

```bash
docker compose down
```

Скриншот: `zadanie-8-stop.png`.

## Задание 9*

Создайте конфигурацию docker-compose для Alertmanager. Обновите конфигурацию Prometheus. Обеспечьте внешний доступ к порту 9093. Приложите скриншот события из Alertmanager.

**Решение 9**

Создан `alertmanager/alertmanager.yml`:

```yaml
route:
  group_by: ['alertname']
  group_wait: 30s
  group_interval: 1m
  repeat_interval: 1h
  receiver: 'web.hook'
receivers:
  - name: 'web.hook'
    webhook_configs:
      - url: 'http://127.0.0.1:5001/'
inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'dev', 'instance']
```

В `prometheus/prometheus.yml` добавлены блоки `alerting` и `rule_files`.

Создан `prometheus/alert_rules.yml`:

```yaml
groups:
  - name: example
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 30s
        labels:
          severity: page
        annotations:
          summary: "Instance {{ $labels.instance }} down"
          description: "{{ $labels.instance }} of job {{ $labels.job }} has been down for more than 5 minutes."
```

Добавлен сервис `alertmanager` в `docker-compose.yml`.

Скриншот алерта: `Zadanie-9.png`.

## Задание 10*

Запустите свой сценарий на чистом железе без предзагруженных образов.

**Решение 10**

```bash
docker compose down
docker image rm -f $(docker image ls -q)
docker compose up -d
```

**Опишите выполненный вами процесс развертывания сценария:**

Я остановил и удалил все контейнеры и локальные образы командой `docker compose down` и `docker image rm -f $(docker image ls -q)`, имитируя чистую машину без предзагруженных образов. Затем запустил `docker compose up -d` — Docker автоматически скачал все необходимые образы (Prometheus, Pushgateway, Grafana, Alertmanager) с Docker Hub, создал сеть `sakellari-sv-my-netology-hw` с подсетью `10.5.0.0/16`, тома для данных и запустил контейнеры в порядке, заданном `depends_on`. После запуска я проверил доступность каждого сервиса через браузер.

**Как вы думаете, зачем может понадобиться такой способ развертывания?**

Такой способ (инфраструктура как код) позволяет воспроизводимо разворачивать весь стек на любой машине одной командой, без ручной настройки. Это удобно для CI/CD (автоматическое создание тестовых сред), для быстрого восстановления после сбоя, для передачи конфигурации коллегам (достаточно склонировать репозиторий) и для документирования инфраструктуры. Кроме того, это исключает ошибки «ручной настройки» и гарантирует одинаковое окружение на всех машинах.
