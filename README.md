# 🎟️ ESI-Entradas: Microservicio de Gestión de Entradas y Pagos

[![Java](https://img.shields.io/badge/Java-19-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Database](https://img.shields.io/badge/Database-MySQL-blue.svg)](https://www.mysql.com/)
[![Stripe](https://img.shields.io/badge/Payments-Stripe%20API-635BFF.svg)](https://stripe.com/)

Microservicio backend perteneciente a la **plataforma distribuida de venta de entradas para eventos**, desarrollado colaborativamente en la Escuela Superior de Informática (UCLM).

Este servicio gestiona el catálogo de espectáculos, la reserva transaccional de butacas/zonas, la pasarela de pagos con **Stripe** y la generación y entrega de entradas.

---

## 🌐 Ecosistema de la Plataforma

Este microservicio forma parte de una arquitectura distribuida compuesta por 3 repositorios:

* 🖥️ **Frontend SPA:** [dpm124/esife](https://github.com/dpm124/esife) (Angular 21 + SSR + Stripe Elements + Cola Virtual).
* 👤 **Microservicio de Usuarios:** [dpm124/esiusuarios](https://github.com/dpm124/esiusuarios) (Spring Boot 3 + Spring Security + OWASP).
* 🎟️ **Microservicio de Entradas:** [dpm124/esientradas](https://github.com/dpm124/esientradas) *(este repositorio)*.

---

## 🚀 Funcionalidades Principales

* **Gestión de Espectáculos y Recintos:** Modelo relacional que soporta escenarios con distribución por butacas numeradas y por zonas de aforo general.
* **Integración con Pasarela Stripe:** Creación de intenciones de pago (*PaymentIntents*) y procesamiento de Webhooks asíncronos para confirmación de transacciones.
* **Patrones de Diseño y Refactorización:**
  * Implementación del patrón **Strategy** para desacoplar el motor de pagos.
  * Jerarquía de clases con **polimorfismo puro** para tipos de ubicación y mapeadores, eliminando comprobaciones acopladas con `instanceof`.
* **Generación de Entradas:**
  * Endpoint `/ticket/pdf/{id}`: Generación dinámica del resguardo de entrada en PDF.
  * Endpoint `/ticket/zip`: Descarga agrupada de entradas para eventos multi-asistencia.
* **Notificaciones por Correo:** Envío automático de confirmaciones de compra con entradas adjuntas.

---

## 🛠️ Tecnologías y Dependencias

* **Lenguaje:** Java 19
* **Framework:** Spring Boot 3
* **Persistencia:** Spring Data JPA / Hibernate contra MySQL
* **Pasarela de Pago:** Stripe Java SDK
* **Notificaciones:** Spring Boot Starter Mail
* **Documentación / API:** Spring Web MVC RESTful APIs

---

## ⚙️ Configuración y Ejecución

### Variables de Entorno Requeridas

Configurar las siguientes variables en el entorno o en el IDE:

```properties
DB_USERNAME=tu_usuario_mysql
DB_PASS=tu_contraseña_mysql
STRIPE_API_KEY=tu_clave_secreta_stripe
STRIPE_WEBHOOK_SECRET=tu_secreto_webhook_stripe
EMAIL_USERNAME=tu_correo@gmail.com
EMAIL_PASSWORD=tu_app_password
```

### Ejecutar con Maven Wrapper

```bash
# Compilar y empaquetar
./mvnw clean package -DskipTests

# Ejecutar el servicio en puerto 8080 (o configurado)
./mvnw spring-boot:run
```
