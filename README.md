# CRM para oficinas virtuales

Sistema web para una empresa de oficinas virtuales y domicilio tributario: tienda, portal de clientes y CRM interno. Proyecto de título (Capstone) desarrollado por un equipo de tres personas.

## Qué incluye

- **CRM:** clientes, contratos, pagos, renovaciones, tickets, correspondencia y tablero por período.
- **Portal de clientes:** documentos, firma, pagos y solicitudes sobre datos personales.
- **Tienda:** servicios y planes administrables desde el CRM.
- **Seguridad:** permisos por rol, seguridad por fila en PostgreSQL, auditoría y verificación en dos pasos.

La firma electrónica y el pago funcionan con simuladores.

## Tecnología

Node.js 22, Express, PostgreSQL, y HTML, CSS y JavaScript sin framework.

## Dónde mirar

| Ruta | Contenido |
|---|---|
| [`oficinademo_DB.sql`](Desarrollo/base%20de%20datos/scripts/oficinademo_DB.sql) | Esquema de 42 tablas, funciones, auditoría y políticas de seguridad por fila |
| [`Diagrama ER`](Desarrollo/base%20de%20datos/Diagrama%20ER) | Modelo de datos por módulo |
| [`src`](Desarrollo/aplicacion/src) | Backend por capas: presentación, negocio y datos |
| [`tests`](Desarrollo/aplicacion/tests) | Pruebas unitarias, de API y de base de datos |

Para instalarlo, ver el [README de la aplicación](Desarrollo/aplicacion/README.md).

## Datos

La empresa Oficina Demo, sus clientes, representantes, RUT y cuentas bancarias son ficticios. Es una copia del proyecto original, publicada sin su historial porque este contenía documentos de la empresa.
