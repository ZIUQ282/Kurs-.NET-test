# Moduł 11: Zaawansowana Infrastruktura — RabbitMQ, Azure, Terraform i Kubernetes

- **Budżet czasu:** `22h`
- **Wymagania wstępne:** Zaliczony **Moduł 10** *(optymalne opanowanie Dockera, Nginx i podstawowych wdrożeń na Linuxie jest tu warunkiem obowiązkowym)*
- **Cel modułu:** Asynchroniczna komunikacja przez broker **RabbitMQ** (z wzorcem Transactional Outbox i DLQ), świadome użycie **MassTransit** (v8 vs v9), wdrażanie aplikacji .NET w **Microsoft Azure** (Container Apps, Azure SQL, Key Vault, Managed Identity), deklarowanie zasobów w **Terraform** oraz rozumienie podstaw **Kubernetes**.
- **Przyrost w projekcie CampaignForge:** Opcjonalne rozprzęgnięcie ciężkiego scoringu przez RabbitMQ + kod `infra/terraform/` (Azure) oraz referencyjne manifesty `infra/k8s/`.

## Struktura katalogu modułu
- `lessons/` — materiały lekcyjne (`11.1`–`11.5`)
- `exercises/` — laboratoria RabbitMQ/Terraform/K8s
- `exam/` — egzamin modułowy i arkusz Code Review

## Lista kontrolna lekcji
- [ ] `11.1` **RabbitMQ** od podstaw — Exchanges, Queues, Dead Letter Queues (DLQ) i wzorzec Transactional Outbox
- [ ] `11.2` Abstrakcja z **MassTransit** — konsumenci, retry policies, Sagi oraz analiza licencji v8 vs v9
- [ ] `11.3` Chmura **Microsoft Azure** dla .NET — Container Apps, Azure SQL, Key Vault, Managed Identity i App Insights
- [ ] `11.4` Infrastructure as Code z **Terraform** — deklarowanie infrastruktury Azure w HCL, zmienne i zarządzanie stanem
- [ ] `11.5` Wprowadzenie do **Kubernetes** — Pody, Deploymenty, Services, Probes, Secrets i kryteria kiedy warto stosować K8s
- [ ] **Egzamin Modułu 11 + Code Review**
