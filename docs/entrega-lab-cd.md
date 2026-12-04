# Laboratorio de empaquetado y despliegue

| Evidencia | Enlace |
| --- | --- |
| Entrega consolidada | [Tag lab-cd](https://github.com/JAlvaradoS16/api-tareas-clase/tree/lab-cd) |
| Imagen de la ejecución histórica buena | `ghcr.io/jalvarados16/api-tareas-clase:6e4a700c991a0f0bd37f00c43b2c160b88aac97b` · [Paquete GHCR](https://github.com/users/JAlvaradoS16/packages/container/package/api-tareas-clase) |
| Despliegue completo, con producción | [Ejecución exitosa](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/45540704227) |
| Versión defectuosa, con staging en rojo y producción omitida | [Ejecución fallida](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/45536799390) |
| Rollback exitoso | [Ejecución de rollback](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/45540229278) · SHA recuperado `f2266b813002dac7ca0f5e2652b9c08ddcbd4060` |
| Configuración y secretos por ambiente | [Ejecución T6](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/47246058084) · [Auditoría](auditoria.md) · [Workflow seguro](despliegue_seguro.yml) |

## Lo que está en el README

La sección [Despliegue y rollback](../README.md#despliegue-y-rollback) incluye:

- [x] Tamaños de `python:3.12` y `python:3.12-slim` y elección de la base.
- [x] Justificación de cada entrada de `.dockerignore`.
- [x] Trazabilidad de la imagen al SHA del commit.
- [x] Cuándo conviene el rollback y cómo lanzarlo.

## Uso de IA

Se usó IA para documentar las exclusiones, explicar la trazabilidad y consolidar las evidencias.
