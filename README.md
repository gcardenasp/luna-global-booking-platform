# Luna Global Travel — Plataforma de Integración de Reservas

## Descripción general

Luna Global Travel Booking Integration Platform es un sistema distribuido basado en arquitectura event-driven, diseñado para centralizar y procesar reservas de viajes provenientes de múltiples OTAs (como WooCommerce y Bokun) y sincronizarlas con SuiteCRM v7.15 como sistema de registro.

La plataforma está construida sobre microservicios, arquitectura serverless en AWS y principios de Domain-Driven Design (DDD) con Hexagonal Architecture, permitiendo escalabilidad, resiliencia y evolución continua sin refactorizaciones estructurales.

---

## Problema que resuelve

En el ecosistema de reservas de viajes, la información suele estar fragmentada entre múltiples canales y sistemas.

Este sistema resuelve:

- Fragmentación de datos entre OTAs
- Falta de centralización en CRM
- Inconsistencias entre canales de venta y backend
- Integraciones punto a punto difíciles de escalar

---

## Arquitectura de alto nivel

```mermaid
flowchart TD

Customer[Cliente]
Woo[WooCommerce]
Bokun[Bokun]
Platform[Plataforma de Integración Luna]
CRM[SuiteCRM]

Customer --> Woo
Customer --> Bokun

Woo --> Platform
Bokun --> Platform

Platform --> CRM
```

---

## Principios arquitectónicos

- Arquitectura Event-Driven
- Anti-Corruption Layer (ACL)
- Hexagonal Architecture
- Consistencia eventual
- Idempotencia

---

## Componentes del sistema

### Ingesta
Node.js + Express

### Core
Java 25 + Spring Boot 4

### Reconciliación
Python 3.13

### AWS
SQS / SNS / DynamoDB

---

## Flujo

Webhook → Ingesta → Evento → SQS → Core → CRM → DynamoDB → SNS → Reconciliación

---

## C4

### C1
Cliente → OTAs → Plataforma → CRM

### C2
Ingesta → Core → CRM + Reconciliación

---

## Stack

- Node.js 24 + Express 5
- Java 25 + Spring Boot 4
- Python 3.13
- AWS (SQS, SNS, DynamoDB)

---