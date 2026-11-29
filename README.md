<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:2563EB&height=200&section=header&text=Vdtry-06&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=38" alt="Vdtry-06 profile banner" />

### Backend · Distributed Systems · DevOps

Building backend systems and exploring the infrastructure that makes them reliable.

[![GitHub](https://img.shields.io/badge/GitHub-Vdtry--06-181717?style=for-the-badge&logo=github)](https://github.com/Vdtry-06)
[![Repositories](https://img.shields.io/badge/Explore-Projects-2563EB?style=for-the-badge&logo=github)](https://github.com/Vdtry-06?tab=repositories)

</div>

---

## 👋 About me

I’m **Vdtry-06**, a software developer focused on backend engineering and system design. I learn by building practical projects—from microservices and high availability to deployment automation and observability.

- 🧩 Exploring **microservices**, **clean architecture**, and **distributed systems**
- ⚙️ Practicing **DevOps**, deployment, and monitoring
- 🌱 Continuously learning through hands-on projects

## 🛠️ Technologies & interests

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F5A800?style=flat-square&logo=grafana&logoColor=white)

`Backend Engineering` · `Microservices` · `System Design` · `High Availability` · `Observability` · `Blockchain`

## 🚀 Featured projects

<a href="https://github.com/Vdtry-06/microservice-online-judge"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Vdtry-06&repo=microservice-online-judge&theme=tokyonight&hide_border=true" alt="Microservice Online Judge repository card" /></a>
<a href="https://github.com/Vdtry-06/high-availability"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Vdtry-06&repo=high-availability&theme=tokyonight&hide_border=true" alt="High Availability repository card" /></a>
<a href="https://github.com/Vdtry-06/monitoring-alerting"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Vdtry-06&repo=monitoring-alerting&theme=tokyonight&hide_border=true" alt="Monitoring and Alerting repository card" /></a>
<a href="https://github.com/Vdtry-06/ecommerce-mvc"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Vdtry-06&repo=ecommerce-mvc&theme=tokyonight&hide_border=true" alt="E-Commerce MVC repository card" /></a>

### E-Commerce checkout flow

The diagram below summarizes the flow verified in the Java/Spring Boot application. The project is a layered Spring Boot application, not a set of independently deployed microservices.

```mermaid
flowchart TD
    C[Customer] --> FE[React storefront]
    FE -->|HTTP REST request| API[Spring Boot API]
    API --> SEC[Spring Security<br/>JWT and OAuth2]
    SEC --> CTRL[Controllers]
    CTRL --> SVC[Services]

    SVC -->|Browse products| DB[(MySQL<br/>products and catalog)]
    SVC -->|Add, update, read cart| REDIS[(Redis<br/>guest and user carts)]
    SVC -->|Create checkout order| DB

    SVC --> PAY[Payment service]
    PAY -->|Create payment URL| VNP[VNPay]
    VNP -->|Redirect customer| C
    VNP -->|Payment callback| API
    API -->|Verify result and update order/payment| PAY
    PAY -->|Persist order, payment, stock| DB
    PAY -->|Remove purchased items| REDIS
    PAY -->|Publish payment confirmation| KAFKA[(Kafka<br/>payment-topic)]
    KAFKA --> CONSUMER[Kafka consumer]
    CONSUMER -->|Persist notification| DB
    CONSUMER -->|Send confirmation email| SMTP[SMTP email]
    SMTP --> C
```

## 📊 GitHub at a glance

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Vdtry-06&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="Vdtry-06 GitHub statistics" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Vdtry-06&layout=compact&theme=tokyonight&hide_border=true" alt="Most used languages" />

</div>

## 🤝 Connect

See all my [repositories](https://github.com/Vdtry-06?tab=repositories) or reach out through [GitHub](https://github.com/Vdtry-06).

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:0F172A&height=100&section=footer" alt="Decorative footer" />

</div>
