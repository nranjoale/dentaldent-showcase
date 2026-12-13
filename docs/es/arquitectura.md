# Arquitectura y decisiones técnicas

[← Volver al README](../../README.md) · [English](../en/architecture.md)

Este documento explica **cómo está construido DentalDent y por qué**. Los fragmentos de código son **ejemplos simplificados escritos para esta vitrina**, no el código del repositorio privado.

## Vista general

| Pieza | Tecnología | Para quién |
|---|---|---|
| API REST | Java 25, Spring Boot 4, Spring Security, Spring Data JPA | Todos los clientes |
| Base de datos | PostgreSQL 18 con migraciones versionadas en Flyway | La API |
| Web | React 19, TypeScript, Vite | Personal y pacientes |
| Escritorio | Electron, empaqueta la misma interfaz de la web | Odontólogo, recepción y auxiliar |
| App móvil | Flutter para Android | Pacientes |
| Despliegue | Docker Compose y Caddy como proxy inverso con HTTPS | Operación |
| Servicios externos | Correo transaccional, WhatsApp Business Cloud API, Firebase Cloud Messaging | Recordatorios y avisos |

## Decisiones que más me enseñaron

### 1. Una API para tres clientes, desde el mismo origen

La web, el escritorio y el móvil hablan con la misma API. El proxy inverso sirve la web y la API desde **el mismo dominio**, así la sesión viaja en una cookie segura y no hace falta abrir CORS a otros orígenes.

### 2. Paquetes por funcionalidad, capas dentro de cada uno

El código de la API se agrupa por lo que hace (agenda, clínico, finanzas, pacientes, notificaciones…). Dentro de cada paquete el flujo siempre es **controlador → servicio → repositorio**.

Una prueba con **ArchUnit** convierte estas reglas en algo que se comprueba solo:

- un controlador nunca usa la base de datos directamente;
- los paquetes transversales (configuración, utilidades, auditoría) no dependen de los de negocio;
- no hay ciclos entre paquetes;
- **ninguna ruta queda sin un rol**: si alguien agrega un endpoint sin `@PreAuthorize`, la prueba falla.

```java
// Ejemplo simplificado de la idea
@ArchTest
static final ArchRule controladoresSinAccesoDirectoADatos =
        noClasses().that().haveSimpleNameEndingWith("Controller")
                   .should().dependOnClassesThat()
                   .haveFullyQualifiedName("org.springframework.jdbc.core.JdbcTemplate");
```

### 3. La base de datos también protege las reglas

Dos citas confirmadas del mismo odontólogo no pueden cruzarse en el tiempo. En vez de confiar solo en el código, la regla vive en PostgreSQL con una **restricción de exclusión** sobre rangos de tiempo:

```sql
-- Ejemplo simplificado
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE cita ADD CONSTRAINT sin_cruce_por_odontologo
    EXCLUDE USING gist (odontologo_id WITH =, tsrange(inicio, fin) WITH &&)
    WHERE (estado IN ('CONFIRMADA', 'ATENDIDA'));
```

Así, aunque dos personas agenden al mismo tiempo, la base rechaza la segunda cita.

### 4. La hora sale de un reloj inyectado

Las reglas de la agenda y de los recordatorios dependen de la hora. Todo el código usa un `Clock` inyectado y la prueba de arquitectura prohíbe `LocalDateTime.now()` sin reloj. Esto permite probar "qué pasa a las 7:59 y a las 8:00" sin esperar.

La integración continua encontró un error real gracias a esto: al guardar fechas con la JVM en UTC aparecía un desplazamiento de 5 horas (Colombia es UTC-5). Se corrigió y quedó una prueba para que no vuelva.

### 5. Pruebas contra PostgreSQL de verdad

Las pruebas de la API usan **PostgreSQL embebido**, no una base en memoria distinta. Así se prueban las restricciones, los tipos y las migraciones tal como funcionan en producción. Hoy son 712 pruebas con 95 % de cobertura de líneas.

### 6. Mínimos privilegios en la base de datos

La API se conecta con un usuario que solo tiene los permisos que necesita sobre cada tabla. Las migraciones corren aparte, en un servicio que se ejecuta antes de la API y luego se detiene.

### 7. Recordatorios sin complicar la arquitectura

Los recordatorios se envían con una tarea programada (`@Scheduled`) que revisa cada hora qué citas se acercan, en lugar de agregar colas o servicios extra. El sistema respeta el cupo diario del proveedor de correo con un contador atómico en la base, y reintenta con un límite.

### 8. Alcance cuidado

Para una clínica pequeña decidí **no** incluir pasarela de pagos (los pagos se registran a mano), mensajería en tiempo real ni facturación electrónica en esta versión. Cada exclusión está documentada con su motivo.

## Seguridad, sin detalles sensibles

- Sesión con JWT en una cookie `HttpOnly` y rotación de la clave de firma.
- Permisos por rol en cada ruta, comprobados por pruebas.
- Bloqueo tras varios intentos fallidos y mensajes que no revelan si una cuenta existe.
- Auditoría de los movimientos financieros, de las firmas del consentimiento y de las consultas a la historia clínica por acceso compartido.
- Escaneo dinámico con OWASP ZAP sin fallas y búsqueda de secretos con gitleaks.
- Ningún secreto, llave ni dato de pacientes se guarda en el repositorio.

La configuración concreta del servidor no se publica a propósito.

## Documentación como parte del producto

El proyecto tiene requisitos funcionales y no funcionales, casos de uso con su matriz de trazabilidad, un **diccionario de datos que es la fuente de verdad del modelo**, más de 250 decisiones de diseño numeradas, diagramas (entidad relación, clases, secuencia, ciclo de vida, arquitectura y despliegue), plan de pruebas, plan de seguridad y plan de despliegue. Un verificador automático revisa que todo eso siga coherente con el código.
