# Александр - Full-Stack

---

## Стек

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-00ADD8?style=flat-square&logo=go&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=grpc&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![REST](https://img.shields.io/badge/REST-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=61DAFB)

![ESP32](https://img.shields.io/badge/ESP32-000000?style=flat-square&logo=espressif&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white)
![FastLED](https://img.shields.io/badge/FastLED-FF0000?style=flat-square&logo=arduino&logoColor=white)

<details>
<summary><b>Также работал с</b></summary>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square)
![Vitest](https://img.shields.io/badge/Vitest-729B1B?style=flat-square)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square)

</details>

---

## Luminus

Web-приложение для рисования на LED-матрице 16×16 через ESP32. Рисунок уходит по WebSocket и синхронизируется между всеми открытыми вкладками в реальном времени.

![Демо](docs/demo.gif)

| Слой | Стек |
| :--- | :--- |
| Server | NestJS, tRPC, Zod, BullMQ, Prisma, PostgreSQL, Redis, Socket.IO |
| Client | React, Vite, Zustand, Socket.IO Client, tRPC Client |
| Firmware | C++ / Arduino / PlatformIO / FastLED / WebSockets |
| Инфраструктура | Docker Compose, nginx, Tailscale Funnel |
| Тесты и API | Unit + Integration, Swagger |

Фичи: real-time синхронизация между вкладками, Undo/Redo, пресеты, загрузка изображений, адаптивная вёрстка.

[→ Репозиторий](https://github.com/foxx32v/luminus)

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=foxx32v&show_icons=true&theme=transparent&hide_border=true&hide_title=true&count_private=true" height="150" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=foxx32v&layout=compact&theme=transparent&hide_border=true&langs_count=8" height="150" />
</p>
