# Mapa de estrategia CI/CD de la API de tareas

Documento de Josué Alvarado Salazar, actualizado a partir de su mapa original y del [proceso manual](DESPLIEGUE_MANUAL.md).

## Flujo de commit a producción

```mermaid
flowchart TD
    A[Cambio en una rama] --> B[Pull request]
    B --> C{CI pasa}
    C -->|No| A
    C -->|Sí| D[Merge a main]
    D --> E[CI y publicación en GHCR con el SHA]
    subgraph ST[Staging]
        F[Arrancar la imagen] --> G{Smoke test pasa}
    end
    E --> F
    G -->|No| H[Producción queda bloqueada]
    H --> I[Rollback manual en staging con un SHA bueno]
    G -->|Sí| J{Revisor aprueba}
    subgraph PR[Producción]
        K[Arrancar la misma imagen] --> L{Smoke test pasa}
    end
    J -->|Sí| K
    J -->|No| M[Despliegue detenido]
    L -->|Sí| N[Versión validada]
    L -->|No| O[Revisar logs y corregir mediante PR]
```

## Ambientes

| Ambiente | Propósito | Cómo llega un cambio | Quién decide |
| --- | --- | --- | --- |
| Local | Desarrollar y ejecutar pruebas rápidas. | El desarrollador arranca la API en su equipo. | Desarrollador. |
| Staging | Validar la imagen publicada en un contenedor del runner. | El pipeline arranca la imagen de GHCR y ejecuta el smoke test. | Pipeline, después de CI y empaquetado. |
| Producción | Validar la promoción de la misma imagen en otro runner. | Un despliegue desde `main` pasa staging y espera revisión. | Revisor del environment. |

## Riesgos del proceso manual y controles

| Paso | Riesgo y consecuencia | Control | Etapa |
| --- | --- | --- | --- |
| Antes de empezar | La confirmación por chat puede omitir pruebas fallidas. | El ruleset exige el check CI. | Pull request |
| 1–2 | SSH como root y un checkout manual permiten borrar archivos o desplegar una revisión equivocada. | Checkout del commit de Actions y contenedor con usuario sin privilegios. | Empaquetado |
| 3 | Instalar dependencias sin fijar versiones puede romper el arranque. | Versiones fijas y build reproducible a partir del Dockerfile. | CI y empaquetado |
| 4 | Copiar el token a mano puede exponerlo o usar el de otro ambiente. | Secreto `API_TOKEN` por environment y arranque con `-e API_TOKEN`. | Despliegue |
| 5–7 | Terminar el proceso equivocado o revisar una sola ruta puede ocultar un fallo. | Contenedor dedicado y smoke test de tres rutas. | Staging y producción |
| Si algo sale mal | Recordar a mano el commit anterior puede llevar a recuperar una revisión incorrecta. | Imagen etiquetada con SHA y rollback manual verificable mediante `/version`. | Recuperación |

## Criterios de éxito

- El check `CI` termina en verde y publica el reporte JUnit.
- `/health` responde con `estado=ok`, `/tareas` responde con éxito y `/version` muestra el ambiente y el SHA esperado.
- El arranque de cada ambiente registra `token_configurado=si`. Producción requiere que staging pase y que un revisor apruebe desde `main`.

## Decisiones y preguntas abiertas

- Los despliegues de este laboratorio viven dentro de los runners. Queda abierta la decisión de cómo notificar a un equipo si se incorpora un servicio persistente.
- Se usó IA para el diagrama original y para actualizarlo al flujo consolidado.
