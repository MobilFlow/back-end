# Automatch — Backend

Backend de la app móvil **Automatch**, desarrollado en **Java con Spring Boot** siguiendo Domain-Driven Design (DDD).

---

## Arquitectura

El proyecto está organizado en **Bounded Contexts**, cada uno con sus capas de `domain`, `application`, `infrastructure` e `interfaces`.

```
automatch-backend/
├── geolocalization/
├── iam/
├── reputation/
├── servicecatalog/
└── servicemanagement/
```

---

## Bounded Contexts

| Contexto | Responsabilidad |
|---|---|
| `geolocalization` | Ubicación de talleres, búsqueda por cercanía y cálculo de distancias |
| `iam` | Registro, login, JWT y gestión de roles de usuario |
| `reputation` | Reseñas, ratings y reputación de talleres |
| `servicecatalog` | Catálogo de servicios automotrices por taller |
| `servicemanagement` | Ciclo de vida de órdenes: `PENDING → ACCEPTED → IN_PROGRESS → COMPLETED` |

---

## Tecnologías

- **Java 17** + **Spring Boot**
- **Spring Security + JWT**
- **Spring Data JPA / Hibernate**
- **MySQL**
- **Swagger / OpenAPI**
- **Maven**

---

## Ejecución

```bash
mvn clean install
mvn spring-boot:run
```

API: `http://localhost:8080`  
Swagger: `http://localhost:8080/swagger-ui/index.html`

---

## Variables de entorno

```properties
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/automatch_db
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=tu_password
JWT_SECRET=tu_clave_secreta
```
