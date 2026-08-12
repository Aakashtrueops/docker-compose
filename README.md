# Docker Metrics Wrapper

This project contains the Docker wrapper setup for the HAProxy challenge.

The setup has two containers:

- HAProxy container
- Telegraf container

HAProxy handles the application traffic and also exposes the Telegraf metrics through `/metrics`.

## Project Structure

docker-metrics-wrapper/
├── docker-compose.yml
├── haproxy/
│   ├── Dockerfile
│   └── haproxy.cfg
└── telegraf/
    ├── Dockerfile
    └── telegraf.conf
