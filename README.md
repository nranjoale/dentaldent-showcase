<p align="center">
  <img src="assets/marca/banner.png" alt="DentalDent, sistema de gestión para clínicas odontológicas" width="100%" />
</p>

<p align="center">
  <b>Español</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-25-0B7A64?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4-0B7A64?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 4" />
  <img src="https://img.shields.io/badge/PostgreSQL-18-153348?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 18" />
  <img src="https://img.shields.io/badge/React-19-153348?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Flutter-Android-153348?style=flat-square&logo=flutter&logoColor=white" alt="Flutter para Android" />
  <img src="https://img.shields.io/badge/Electron-Windows-153348?style=flat-square&logo=electron&logoColor=white" alt="Electron para Windows" />
  <img src="https://img.shields.io/badge/Docker-Compose-153348?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
  <br/>
  <img src="https://img.shields.io/badge/estado-preparando%20piloto-F2E8DC?style=flat-square" alt="Estado: preparando el piloto" />
  <img src="https://img.shields.io/badge/pruebas-1.850%2B-0F9E81?style=flat-square" alt="Más de 1.850 pruebas automatizadas" />
  <img src="https://img.shields.io/badge/c%C3%B3digo-privado-666666?style=flat-square" alt="Código privado" />
</p>

<p align="center">
  <a href="#qué-es-dentaldent">Qué es</a> ·
  <a href="#así-se-ve">Así se ve</a> ·
  <a href="#qué-hace">Qué hace</a> ·
  <a href="#arquitectura">Arquitectura</a> ·
  <a href="#calidad-y-pruebas">Calidad</a> ·
  <a href="#cómo-lo-construyo">Cómo lo construyo</a> ·
  <a href="#avance">Avance</a> ·
  <a href="#autor">Autor</a>
</p>

---

> [!NOTE]
> Este repositorio es una **vitrina** del proyecto: muestra la idea, el diseño, la arquitectura y el avance. **El código fuente está en un repositorio privado** mientras el sistema se prepara para usarse en una clínica real. Aquí no hay código, claves ni datos de pacientes; todas las capturas usan **datos ficticios**.

## Qué es DentalDent

DentalDent es un sistema de gestión para **clínicas odontológicas pequeñas** (de 1 a 5 sillones). Es mi proyecto de grado del tecnólogo en Análisis y Desarrollo de Software del SENA, y lo construyo solo desde agosto de 2026 para una clínica real de Cali, Colombia.

**El problema.** Una clínica pequeña suele llevar la agenda, las historias clínicas y los pagos en papel, en hojas de cálculo o en mensajes sueltos. Se pierden citas, cuesta seguir un tratamiento y nadie sabe con certeza cuánto debe cada paciente.

**La solución.** Un solo sistema, con una API REST y tres clientes, que reúne la agenda, la historia clínica con odontograma, las finanzas, los recordatorios y la administración de la clínica, con permisos distintos para cada rol.

### En números

| | | | |
|:---:|:---:|:---:|:---:|
| **78**<br/>requisitos funcionales | **71**<br/>casos de uso | **43**<br/>tablas en el modelo de datos | **250+**<br/>decisiones de diseño documentadas |
| **5**<br/>roles con permisos distintos | **3**<br/>clientes sobre una API | **1.850+**<br/>pruebas automatizadas | **95 %**<br/>cobertura de líneas de la API |

<sub>Cifras del 13 de diciembre de 2026.</sub>

## Así se ve

<p align="center">
  <img src="assets/gif/recorrido-web.gif" alt="Recorrido por la web: agenda del día, ficha del paciente, registro de paciente, confirmación y panel del administrador" width="90%" />
  <br/><sub>Recorrido por la web del personal: agenda del día, ficha del paciente, registro, confirmación y panel del administrador.</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/capturas/agenda-del-dia.png" alt="Agenda del día de la recepción" /><br/><sub><b>Agenda del día.</b> Citas por odontólogo, estado de la visita y firma pendiente del consentimiento.</sub></td>
    <td width="50%"><img src="assets/capturas/ficha-paciente-oscuro.png" alt="Ficha del paciente en modo oscuro" /><br/><sub><b>Ficha del paciente</b> en modo oscuro, con sus próximas citas y acciones.</sub></td>
  </tr>
  <tr>
    <td><img src="assets/capturas/registrar-paciente.png" alt="Formulario para registrar un paciente" /><br/><sub><b>Registro de paciente</b> con la autorización de tratamiento de datos.</sub></td>
    <td><img src="assets/capturas/catalogo-componentes.png" alt="Catálogo de componentes del sistema de diseño" /><br/><sub><b>Sistema de diseño propio</b>: botones, chips de estado y colores con contraste accesible.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center"><img src="assets/gif/guia-interactiva-agenda.gif" alt="Guía interactiva paso a paso de la agenda" /><br/><sub><b>Guías interactivas</b> que explican cada módulo paso a paso.</sub></td>
    <td width="50%" align="center"><img src="assets/gif/tema-claro-oscuro.gif" alt="Cambio entre modo claro y modo oscuro" /><br/><sub><b>Modo claro y oscuro</b> en toda la web.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="assets/capturas/inicio-sesion-movil.png" alt="Inicio de sesión en una pantalla de celular" width="22%" />
  &nbsp;&nbsp;
  <img src="assets/capturas/registrar-paciente-movil.png" alt="Registro de paciente en una pantalla de celular" width="22%" />
  <br/><sub>La web se adapta a pantallas de celular de 360 px.</sub>
</p>

Más capturas en [`assets/capturas/`](assets/capturas/).

## Qué hace

| Módulo | Qué resuelve |
|---|---|
| 📅 **Agenda y citas** | Disponibilidad por odontólogo, agendar, reprogramar y cancelar, avance de la visita (llegó, entró a consulta, atendido o no llegó) y seguimiento de inasistencias. |
| 🦷 **Historia clínica** | Notas de consulta, **odontograma** con historial por diente, antecedentes médicos, planes de tratamiento y consentimiento firmado desde el celular con un código QR. |
| 🔔 **Comunicación** | Recordatorios automáticos por **correo**, **WhatsApp** y **notificaciones al celular**, con su estado de entrega y respeto por quien no quiere ser contactado. |
| 💰 **Finanzas** | Presupuestos, pagos registrados a mano, promociones y saldo de cada paciente, con auditoría de cada movimiento. |
| ⚙️ **Administración** | Personal y roles, servicios, horario de atención, plantillas, versiones de la política de datos y del consentimiento, consultas y reclamos. |
| 🤝 **Acceso compartido** | Un odontólogo puede dar acceso de solo lectura a un caso clínico a otro colega, por tiempo limitado. |
| 📊 **Reportes** | Citas, inasistencias, tratamientos más pedidos y reporte financiero exportable. |

### Cinco roles, cinco experiencias

| Rol | Qué hace | Dónde |
|---|---|---|
| Administrador | Configura la clínica, el personal, los servicios y ve los reportes | Web |
| Odontólogo | Atiende: historia clínica, odontograma y planes de tratamiento | Web y escritorio |
| Recepcionista | Pacientes, citas, presupuestos, pagos y recordatorios | Web y escritorio |
| Auxiliar | Agenda del día y avance de la visita, en solo lectura | Web y escritorio |
| Paciente | Sus citas, su tratamiento, sus promociones y notificaciones | App móvil y web |

## Arquitectura

Una sola **API REST** atiende a tres clientes. En el servidor, un proxy inverso sirve la web y la API desde el mismo origen con HTTPS.

```mermaid
flowchart LR
    subgraph Clientes
        W["🌐 Web<br/>React + TypeScript"]
        D["🖥️ Escritorio<br/>Electron (Windows)"]
        M["📱 App móvil<br/>Flutter (Android)"]
    end

    subgraph Servidor["Servidor Linux · Docker Compose"]
        P["Proxy inverso<br/>Caddy · HTTPS"]
        A["API REST<br/>Java 25 · Spring Boot"]
        B[("PostgreSQL 18<br/>migraciones con Flyway")]
    end

    subgraph Externos["Servicios externos"]
        E["✉️ Correo"]
        WA["💬 WhatsApp Business"]
        F["🔔 Firebase Cloud Messaging"]
    end

    W --> P
    D --> P
    M --> P
    P --> A
    A --> B
    A --> E
    A --> WA
    A --> F
```

**Dentro de la API** el código está organizado **por funcionalidad** (agenda, clínico, finanzas, pacientes…) y cada funcionalidad sigue el mismo flujo en capas:

```mermaid
flowchart LR
    C["Controlador<br/>REST + validación"] --> S["Servicio<br/>reglas del negocio"] --> R["Repositorio<br/>Spring Data JPA"] --> DB[("PostgreSQL")]
    SEC["Spring Security<br/>permisos por rol"] -.protege.-> C
```

Una prueba de arquitectura con **ArchUnit** hace cumplir esas reglas en cada compilación: un controlador no habla con la base de datos, no hay ciclos entre paquetes, la hora siempre sale de un `Clock` inyectado (para poder probarla) y **toda ruta nueva sin un rol definido rompe la prueba**.

Más detalle en [Arquitectura y decisiones técnicas](docs/es/arquitectura.md).

### Modelo de datos (vista simplificada)

```mermaid
erDiagram
    PACIENTE ||--o{ CITA : agenda
    ODONTOLOGO ||--o{ CITA : atiende
    SERVICIO ||--o{ CITA : incluye
    CITA ||--o{ RECORDATORIO : genera
    PACIENTE ||--o{ PLAN_TRATAMIENTO : sigue
    PLAN_TRATAMIENTO |o--o{ CITA : agrupa
    PACIENTE ||--o{ PRESUPUESTO : recibe
    PRESUPUESTO ||--o{ PAGO : abona
    PACIENTE ||--o| HISTORIAL_CLINICO : tiene
    HISTORIAL_CLINICO ||--o{ NOTA_CONSULTA : acumula
    HISTORIAL_CLINICO ||--o| ODONTOGRAMA : incluye
    ODONTOGRAMA ||--o{ ESTADO_DIENTE : registra
```

<sub>El modelo real tiene 43 tablas y 32 enumeraciones, documentadas en un diccionario de datos que es la fuente de verdad del proyecto.</sub>

## Calidad y pruebas

| Parte | Pruebas automatizadas | Herramientas |
|---|---:|---|
| API | 712 | JUnit 5, Mockito, PostgreSQL embebido, ArchUnit, JaCoCo (95 % de líneas) |
| Web | 920 | Vitest, Testing Library, pruebas de accesibilidad |
| App móvil | 185 + 8 de integración | `flutter test` |
| Escritorio | 15 + 16 de extremo a extremo | Pruebas unitarias y Playwright |

Además:

- **Accesibilidad:** contraste AA en los colores de la marca, navegación con teclado y la web probada con letra al 200 %.
- **Seguridad:** sesión con JWT en cookie y rotación de la clave, permisos por rol en cada ruta, bloqueo tras intentos fallidos, auditoría de los movimientos financieros y un escaneo dinámico con OWASP ZAP sin fallas. Los detalles de la configuración no se publican.
- **Datos personales:** autorización de tratamiento de datos versionada y un flujo de consultas y reclamos del titular, pensado para la ley colombiana de protección de datos.
- **Documentación coherente:** un verificador revisa que requisitos, casos de uso, modelo de datos y código digan lo mismo.

## Cómo lo construyo

Desarrollo DentalDent **con agentes de IA**, siguiendo reglas escritas en el repositorio. Mi papel es:

1. **Definir qué se construye**: entrevisté a la odontóloga, a la recepcionista y al dueño de la clínica para levantar los requisitos.
2. **Revisar lo que propone la IA** y corregir las decisiones de diseño que no convencen.
3. **Cuidar que el código se pueda mantener**: cada cambio llega por pull request con sus pruebas, y cada decisión queda registrada con su motivo.
4. **Decidir qué entra** y mantener la documentación al día con el código.

Lo que más he aprendido: modelar datos con cuidado antes de programar, escribir pruebas que protejan las reglas del negocio y documentar el *por qué* de cada decisión.

## Avance

```mermaid
timeline
    title DentalDent en 2026
    Agosto : Idea y alcance del proyecto
    Septiembre : Entrevistas con la clínica : Guía de estilos : Primeros requisitos y casos de uso
    Octubre : Modelo de datos : Bocetos en Figma : Empieza la construcción de la API y la web
    Noviembre : App de escritorio y app móvil : WhatsApp y notificaciones probados en un celular real : Auditoría completa y correcciones
    Diciembre : Guías interactivas y modo oscuro : Auditoría hacia un producto mínimo viable : Plan de mejoras por fases
```

**Ahora mismo** preparo el sistema para operar en la clínica: copias de seguridad fuera del servidor, manual de continuidad y pruebas de carga.

**Siguiente:** integración continua completa, versión `/api/v1` del contrato de la API y el piloto en la clínica. Hoja de ruta completa en [docs/es/avance.md](docs/es/avance.md).

## Autor

**Alejandro Naranjo Gallego**, desarrollador backend en formación (Java y Spring Boot), Cali, Colombia.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Alejandro%20Naranjo%20Gallego-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alejandro-naranjo-gallego)
[![GitHub](https://img.shields.io/badge/GitHub-nranjoale-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nranjoale)

Si quieres ver el código en una entrevista o tienes preguntas sobre el proyecto, escríbeme a **alejonaranjo2007@gmail.com**.

---

<sub>© 2026 Alejandro Naranjo Gallego. Todos los derechos reservados. Este repositorio solo contiene documentación e imágenes de muestra; el nombre y el logo de DentalDent son parte del proyecto.</sub>
