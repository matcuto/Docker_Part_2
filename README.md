# Домашнее задание к занятию "Docker. Часть 2" - Якшев Тимур

### Задание 1

Docker Compose — инструмент для описания и запуска многоконтейнерных приложений. С помощью Docker Compose можно создать один YAML-файл для определения служб и с помощью одной команды запустить или остановить все, что нужно при развертывании многоконтейнерных приложений.

### Задание 2

```
version: "3.9"
services: {}
volumes: {}
networks:
  yakshev-ai-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
        
```

### Задание 3

```
services:
  prometheus:
    image: prom/prometheus:v2.36.2
    container_name: yakshev_tr-netology-prometheus
    volumes:
      - ./prometheus/:/etc/prometheus/
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    ports:
      - "9090:9090"
    networks:
      - yakshev_tr-my-netology-hw
```

### Задание 4

```
version: "3.9"

services:
  prometheus:
    image: prom/prometheus:v2.36.2
    container_name: yakshev_tr-netology-prometheus
    volumes:
      - ./prometheus/:/etc/prometheus/
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    ports:
      - "9090:9090"
    networks:
      - yakshev_tr-my-netology-hw

  pushgateway:
    image: prom/pushgateway:v1.4.3
    container_name: yakshev_tr-netology-pushgateway
    ports:
      - "9091:9091"
    networks:
      - yakshev_tr-my-netology-hw

volumes:
  prometheus_data:

networks:
  yakshev_tr-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```

### Задание 5

```
version: "3.9"

services:
  prometheus:
    image: prom/prometheus:v2.36.2
    container_name: yakshev_tr-netology-prometheus
    volumes:
      - ./prometheus/:/etc/prometheus/
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    ports:
      - "9090:9090"
    networks:
      - yakshev_tr-my-netology-hw

  pushgateway:
    image: prom/pushgateway:v1.4.3
    container_name: yakshev_tr-netology-pushgateway
    ports:
      - "9091:9091"
    networks:
      - yakshev_tr-my-netology-hw

  grafana:
    image: grafana/grafana:latest
    container_name: yakshev_tr-netology-grafana
    ports:
      - "80:3000"
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/custom.ini
    volumes:
      - grafana_data:/var/lib/grafana
      - ./custom.ini:/etc/grafana/custom.ini:ro
    networks:
      - yakshev_tr-my-netology-hw

volumes:
  prometheus_data:
  grafana_data:

networks:
  yakshev_tr-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```

### Задание 6

Настроена поочередность запуска контейнеров: Pushgateway → Prometheus → Grafana. Добавлены режимы перезапуска alwaysдля всех контейнеров. Все контейнеры используют сетьLugininaV-my-netology-hw. Сценарий запущен в detached-режиме с помощью docker compose up -d.

### Задание 7

```
version: "3.9"

services:
  prometheus:
    image: prom/prometheus:v2.36.2
    container_name: yakshev_tr-netology-prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus/:/etc/prometheus/
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    ports:
      - "9090:9090"
    networks:
      - yakshev_tr-my-netology-hw

  pushgateway:
    image: prom/pushgateway:v1.4.3
    container_name: yakshev_tr-netology-pushgateway
    restart: unless-stopped
    depends_on:
      - prometheus
    ports:
      - "9091:9091"
    networks:
      - yakshev_tr-my-netology-hw

  grafana:
    image: grafana/grafana:latest
    container_name: yakshev_tr-netology-grafana
    restart: unless-stopped
    depends_on:
      - prometheus
    ports:
      - "80:3000"
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/custom.ini
    volumes:
      - grafana_data:/var/lib/grafana
      - ./custom.ini:/etc/grafana/custom.ini:ro
    networks:
      - yakshev_tr-my-netology-hw

volumes:
  prometheus_data:
  grafana_data:

networks:
  yakshev_tr-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```
![Скриншот к заданию 7](https://github.com/matcuto/Docker_Part_2/blob/main/img/2026-12-28_12-30-13.png)
![Скриншот к заданию 7](https://github.com/matcuto/Docker_Part_2/blob/main/img/7.png)

### Задание 8

```
![Скриншот к заданию 8]([https://github.com/matcuto/Docker_Part_2/blob/main/img/7.png](https://github.com/matcuto/Docker_Part_2/blob/main/img/8.png))
```

