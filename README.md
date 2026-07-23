# ⚙️ Banking Config Server

Servidor de configuración centralizada del sistema bancario. Basado en **Spring Cloud Config Server**, provee configuración externa a todos los microservicios del sistema desde un único punto.

## 📌 ¿Qué hace este servicio?

En lugar de que cada microservicio tenga su propia configuración dispersa, el Config Server centraliza todo:

```
Sin Config Server:
  user-service        → tiene su propio application.yml
  account-service     → tiene su propio application.yml
  transaction-service → tiene su propio application.yml

Con Config Server:
  todos los servicios → piden su configuración aquí ✅
```

## 🛠️ Stack tecnológico

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 21 (LTS) | Lenguaje principal |
| Spring Boot | 3.x | Framework base |
| Spring Cloud Config | 4.x | Servidor de configuración |
| Maven | 3.x | Gestión de dependencias |

## ▶️ Puerto

| Entorno | Puerto |
|---|---|
| Local | 8888 |

## 🚀 Correr el servicio

```bash
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/banking-config-server
cd banking-config-server

# Compilar
mvn clean install

# Correr
mvn spring-boot:run
```

## 📁 Estructura del proyecto

```
banking-config-server/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/banking/configserver/
│       │       └── ConfigServerApplication.java
│       └── resources/
│           └── application.yml
└── pom.xml
```

## ⚙️ Configuración principal

```yaml
# application.yml
server:
  port: 8888

spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/TU_USUARIO/banking-config-repo
```

## 🗂️ Repositorios relacionados

- [banking-infrastructure](https://github.com/TU_USUARIO/banking-infrastructure)
- [banking-gateway](https://github.com/TU_USUARIO/banking-gateway)
- [banking-user-service](https://github.com/TU_USUARIO/banking-user-service)
- [banking-account-service](https://github.com/TU_USUARIO/banking-account-service)
- [banking-transaction-service](https://github.com/TU_USUARIO/banking-transaction-service)
- [banking-notification-service](https://github.com/TU_USUARIO/banking-notification-service)
