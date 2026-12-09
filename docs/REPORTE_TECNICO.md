# Reporte técnico - Pipeline CI/CD de la API de tareas

> Autor: Josué Alvarado Salazar · Repositorio: [api-tareas-clase](https://github.com/JAlvaradoS16/api-tareas-clase) · Tag de referencia: [lab-ops](https://github.com/JAlvaradoS16/api-tareas-clase/tree/lab-ops)

## 1. Resumen

El pipeline valida cada pull request hacia `main` con Ruff y pytest y conserva el reporte JUnit.
Una vez integrado el cambio, construye una imagen Docker y la publica en GHCR con el SHA del commit.
Staging comprueba el estado del contenedor y la versión de la API. Tras la aprobación de un revisor, producción prueba la misma imagen.
Los despliegues del laboratorio se ejecutan dentro de runners de GitHub Actions. Un workflow manual permite recuperar una imagen anterior en staging.

## 2. Flujo del pipeline

```mermaid
flowchart TD
    A[Cambio en una rama] --> B[Pull request hacia main]
    B --> C[CI del pull request]
    C --> D{CI aprobado}
    D -->|No| A
    D -->|Sí| E[Merge a main]
    E --> F[CI de main]
    W[Ejecución manual desde main] --> F
    F -->|Éxito| G[Empaquetar y publicar imagen en GHCR]
    subgraph ST[Environment staging]
        H[Arrancar imagen, esperar estado healthy y validar SHA]
        R[Rollback manual con SHA anterior]
    end
    G --> H
    H -->|Fallo| X[Se detiene la promoción]
    H -->|Éxito| I{Aprobación del revisor}
    I -->|Rechazada| X
    subgraph PRD[Environment produccion]
        J[Arrancar la misma imagen y validar SHA]
    end
    I -->|Aprobada| J
    K[Solicitud manual de rollback] --> R
```

## 3. Etapas y decisiones

| Etapa o job | Qué hace | Qué lo dispara | Decisión técnica y alternativa descartada |
| --- | --- | --- | --- |
| CI | Valida que la API se pueda cargar, ejecuta Ruff y pytest con un mínimo de 80 % de cobertura, y publica JUnit. | Pull request hacia `main`, push a `main` o ejecución manual. | Un check obligatorio protege `main` frente a cambios que no pasan la validación. Una revisión manual por sí sola no garantiza que se corran las pruebas. |
| Empaquetar | Construye y publica en GHCR una imagen con el SHA como tag y como etiqueta OCI de revisión. | CI exitoso en una ejecución de `main` que no sea de pull request. | El SHA identifica el commit de cada build. Una etiqueta móvil como `latest` dificulta identificar la revisión que se probó. |
| Staging | Descarga la imagen, comprueba su estado de salud y ejecuta el smoke test con el SHA esperado. Publica logs y un resumen. | Empaquetado exitoso. | Comprobar salud y versión permite detectar una aplicación caída y una aplicación sana que ejecuta otra revisión. |
| Producción | Arranca la imagen validada en staging, ejecuta el smoke test y publica logs. | Empaquetado y staging exitosos, con aprobación del environment. | Promover la misma imagen conserva lo verificado en staging. Un segundo build podría introducir diferencias. |
| Rollback | Valida el SHA solicitado, descarga esa imagen y comprueba su versión al levantarla en staging. | Ejecución manual con el SHA completo. | Recuperar una imagen ya publicada permite volver a una revisión conocida sin reconstruirla. |

## 4. Configuración, variables y secretos

| Nombre | Tipo | Environment o alcance | Para qué sirve |
| --- | --- | --- | --- |
| `APP_ENV` | Variable de GitHub Actions | `staging` y `produccion` | Identifica el ambiente que devuelve `/version`. |
| `API_TOKEN` | Secreto de GitHub Actions | `staging` y `produccion` | Protege `POST /tareas`. El valor se pasa al contenedor al arrancar. |
| `APP_VERSION` | Argumento de build y variable de la imagen | Imagen Docker | Hace que `/version` reporte el SHA incorporado al construir la imagen. |
| `VERSION_ESPERADA` | Variable del paso de smoke test | Staging, producción y rollback | Compara lo que reporta la API con el SHA que corresponde a la ejecución o al rollback. |
| `GITHUB_TOKEN` | Token temporal de GitHub Actions | Job | Permite el checkout y, según los permisos del job, el acceso a GHCR. |

El permiso base de ambos workflows es `contents: read`. CI usa ese permiso para el checkout. Empaquetar añade `packages: write` para publicar. Staging, producción y rollback añaden `packages: read` para descargar imágenes. Producción requiere un revisor y admite despliegues desde `main`.

## 5. Evidencia

| Evidencia | Enlace |
| --- | --- |
| Ejecución completa en verde con aprobación, resumen y logs | [CI/CD de T7](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/47257548591) |
| Imagen en GHCR con el tag del SHA | `ghcr.io/jalvarados16/api-tareas-clase:f13d8de6fdee90c34e5fecb281b23bf91a6a8705` · [Paquete GHCR](https://github.com/users/JAlvaradoS16/packages/container/package/api-tareas-clase) |
| Fallo detenido por el pipeline | [Staging falló y producción quedó omitida en T5](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/45536799390) |
| Ejecución verificada del rollback | [Rollback en staging del laboratorio consolidado](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/47248214545) |
| Pull request del cambio validado hasta producción | [PR #19](https://github.com/JAlvaradoS16/api-tareas-clase/pull/19) |

El SHA de la imagen de T7 coincide con el reportado por `/version` en staging y producción y con la etiqueta OCI `org.opencontainers.image.revision`. El tag `lab-ops` apunta a ese commit. El diagnóstico se integró después mediante el [PR #20](https://github.com/JAlvaradoS16/api-tareas-clase/pull/20). Queda pendiente una evidencia específica de T7 detenida por Ruff o por cobertura.

## 6. Fallos diagnosticados

### Caso 1 de T7 · Gunicorn no puede importar la aplicación

```text
ModuleNotFoundError: No module named 'app'
[2026-11-01 20:02:55 +0000] [1] [ERROR] Reason: Worker failed to boot.
SMOKE FALLO: /health no responde
```

**Causa.** El Dockerfile del caso copiaba el contenido de `app/` directamente al directorio de trabajo. Gunicorn buscaba el paquete `app` desde ahí y el worker fallaba al arrancar.

**Corrección.** La imagen del repositorio usa `COPY app/ app/` para conservar la estructura que espera Gunicorn.

**Control actual.** El pipeline espera que el contenedor esté sano en staging y guarda sus logs. Si Gunicorn no arranca, staging falla y bloquea la promoción a producción.

### Caso 2 de T7 · La API responde con una versión inesperada

```text
OK /version -> {"ambiente":"staging","version":"dev"}
SMOKE FALLO: se esperaba la version 3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e
```

**Causa probable.** La imagen quedó con el valor por defecto de `APP_VERSION`. El log por sí solo no permite confirmar qué paso omitió el SHA.

**Corrección y control actual.** El build pasa el SHA como `APP_VERSION` y los smoke tests de staging y producción exigen que `/version` devuelva exactamente el SHA esperado.

Los tres casos del material están en el [diagnóstico de logs](diagnostico-logs.md).

## 7. Mejoras pendientes

- Validar la importación de `app` dentro de la imagen recién construida, antes de publicarla en GHCR. Eso detectaría un paquete mal copiado en el job de empaquetado.
- Añadir en producción una prueba de `POST /tareas` con un cuerpo válido y sin autorización. Debe devolver `401`. Esto detectaría una API que acepta escrituras porque el token no llegó al contenedor.
- Ejecutar y documentar en una rama de prueba un fallo intencional de Ruff o cobertura para dejar evidencia del bloqueo del quality gate de T7.

## 8. Uso de herramientas de IA

- ChatGPT se usó para analizar los logs de T7 y proponer controles para los fallos observados.
- Codex se usó para completar este reporte a partir de los workflows, los documentos del repositorio y la evidencia de GitHub Actions.
