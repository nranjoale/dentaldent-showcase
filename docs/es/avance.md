# Avance y hoja de ruta

[← Volver al README](../../README.md) · [English](../en/progress.md)

Última actualización: **13 de diciembre de 2026**.

## Dónde está hoy

| Área | Estado |
|---|---|
| Requisitos, casos de uso y modelo de datos | ✅ Completos y trazados entre sí |
| API REST | ✅ Funciones principales listas, 712 pruebas |
| Web del personal y del paciente | ✅ Lista, con guías interactivas, modo oscuro y diseño adaptable |
| App de escritorio (Windows) | ✅ Lista para recepción, odontólogo y auxiliar |
| App móvil (Android) | ✅ Lista para pacientes, con notificaciones |
| Recordatorios por correo, WhatsApp y notificaciones | ✅ Probados en un celular real |
| Preparación para operar en la clínica | 🔄 En curso: copias de seguridad fuera del servidor, manual de continuidad, pruebas de carga |
| Piloto en la clínica | ⏳ Después de las compuertas de seguridad del plan de despliegue |

## Cómo llegó hasta aquí

### Agosto y septiembre de 2026: entender el problema

- Definí la idea y el alcance del proyecto.
- Entrevisté a la odontóloga y a la recepcionista de la clínica, y luego validé el alcance con el dueño.
- Primera versión de los requisitos, los casos de uso y la guía de estilos (tipografía Poppins y la paleta verde y azul de la marca).

### Octubre de 2026: diseñar y empezar a construir

- Diccionario de datos y decisiones de diseño numeradas.
- Bocetos de las pantallas en Figma.
- Arranca la construcción: API con autenticación, usuarios y roles, pacientes, agenda y recordatorios; primera versión de la web.
- Revisión independiente de la API con 25 hallazgos, todos atendidos.

### Noviembre de 2026: completar los clientes y auditar

- App de escritorio en Electron, app móvil en Flutter y prototipos navegables en Figma.
- Recordatorios por WhatsApp y notificaciones al celular, probados en un teléfono real.
- Auditoría completa del proyecto (documentación, base de datos, seguridad y pruebas) y un plan de corrección.

### Diciembre de 2026: pulir y pensar en producto

- Guías interactivas en cada módulo, modo oscuro y una web más moderna y accesible.
- Nuevos estados del odontograma, antecedentes médicos y archivo clínico del paciente.
- Auditoría hacia un **producto mínimo viable** con 35 hallazgos y un plan de mejoras por fases; las fases 0, 1, 3 y 4 ya están cerradas.

## Lo que sigue

1. **Integración continua completa** en GitHub Actions para todas las partes del sistema.
2. **Versionar el contrato de la API** (`/api/v1`) y generar los tipos de los clientes desde ese contrato.
3. **Pruebas de carga en el servidor** y prácticas de restauración de copias de seguridad.
4. **Piloto en la clínica** con datos reales, después de cumplir las compuertas de seguridad.
5. Más adelante: varias sedes o clínicas, personalización por clínica, el reporte de salud RIPS y la facturación electrónica.

## Fuera del alcance de esta versión

- Pasarela de pagos en línea (los pagos se registran a mano).
- Mensajería en tiempo real.
- Firma digital certificada.
- App para iOS.
