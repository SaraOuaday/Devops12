# Lab 12 Git : Containerisation d'une Architecture Microservices avec Docker


Architecture à 3 microservices Spring Boot (`user-service` `:8081`, `product-service` `:8082`, `order-service` `:8083` utilisant `RestTemplate` + `USER_SERVICE_URL` / `PRODUCT_SERVICE_URL`), avec un `Dockerfile` dédié par service et déploiement sur réseau Docker `microservices-net`.

## Commandes principales

```bash
docker network create microservices-net
# Compiler les 3 services puis lancer les 3 conteneurs reliés sur microservices-net
```

## Captures d'écran d'exécution

<img width="983" height="399" alt="01-build-trois-microservices" src="https://github.com/user-attachments/assets/0f4d2e65-1ba6-49d6-aa2b-a39cdd347010" />
<img width="983" height="399" alt="03-dockerfiles-et-reseau-microservices" src="https://github.com/user-attachments/assets/7822856f-066d-49a0-80fd-ae5ab6562ece" />
<img width="1280" height="800" alt="02-communication-inter-services-live" src="https://github.com/user-attachments/assets/e6fb15d0-ecb4-4062-91ac-368c9a09ef04" />
