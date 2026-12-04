# API de tareas

Aplicación de laboratorio del curso SOFT-756 (Implementación de CI/CD y Prácticas DevOps). Es una
API pequeña en Python (Flask) que guarda tareas en memoria. El código de la aplicación casi no
cambia durante el curso: lo que crece es el **pipeline** que la construye, la prueba, la empaqueta
y la despliega.

## Endpoints

| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/health` | `{"estado": "ok"}` si la API está viva |
| GET | `/version` | Versión desplegada y ambiente (`APP_VERSION`, `APP_ENV`) |
| GET | `/tareas` | Lista de tareas |
| GET | `/tareas/<id>` | Una tarea, o 404 |
| POST | `/tareas` | Crea una tarea con `{"titulo": "..."}`; 201, o 400 si el título no es válido |

Si la variable `API_TOKEN` tiene valor, `POST /tareas` exige el encabezado
`Authorization: Bearer <token>`. Las lecturas no lo exigen.

## Configuración

| Variable | Para qué sirve | Valor por defecto |
|---|---|---|
| `APP_ENV` | Nombre del ambiente (desarrollo, staging, produccion) | `desarrollo` |
| `APP_VERSION` | Versión que reporta `/version` | `dev` |
| `API_TOKEN` | Token que protege `POST /tareas` | sin valor (no se exige) |

## Correr en local

Requisitos: Python 3.10 o posterior, Git y una terminal Bash (en Windows, **Git Bash**).

```bash
python -m venv .venv
source .venv/bin/activate          # en Windows (Git Bash): source .venv/Scripts/activate
python -m pip install -r requirements-dev.txt
bash scripts/pruebas.sh            # corre las pruebas
python -m flask --app app run --port 8000
```

Con la API en marcha, en otra terminal:

```bash
bash scripts/smoke.sh http://localhost:8000
```

Resultado esperado:

```text
Smoke test contra http://localhost:8000
OK /health
OK /version -> {"ambiente":"desarrollo","version":"dev"}
OK /tareas
Smoke test superado
```

## Estructura

```text
app/            código de la API (config.py lee las variables de entorno)
tests/          pruebas con pytest
scripts/        pruebas.sh y smoke.sh: los mismos comandos en local y en el pipeline
docs/           documentación del flujo de entrega
requirements.txt       dependencias de la aplicación, con versión fija
requirements-dev.txt   dependencias para desarrollar y probar
```

## Laboratorios

- T1 · [Mapa de estrategia CI/CD](docs/mapa-cicd.md).
- T2 · El ruleset `proteger-main` exige un pull request y el check `CI`. [PR de la prueba rota](https://github.com/JAlvaradoS16/api-tareas-clase/pull/2).
- T3 · [Diagnóstico de los tres fallos y evidencia JUnit](docs/diagnostico-ci.md). El job `CI` valida el arranque, usa caché de pip y publica `reporte-pruebas` incluso si pytest falla.
- T4 y T5 · [Entrega de empaquetado y despliegue](docs/entrega-lab-cd.md).
- T6 · [Auditoría](docs/auditoria.md) y [workflow corregido](docs/despliegue_seguro.yml).

## Despliegue y rollback

El workflow `CI/CD` ejecuta las pruebas en los pull requests hacia `main`. Un push a `main` o una ejecución manual desde esa rama también construye y publica la imagen en GHCR. Staging comprueba la imagen con un smoke test y producción usa la misma después de la aprobación. El environment de producción admite solo `main`.

### Imagen y trazabilidad

El tag de GHCR es el SHA completo. La etiqueta OCI `org.opencontainers.image.revision` conserva el SHA si se cambia el tag. `GET /version` devuelve el mismo SHA que recibió el Dockerfile mediante `APP_VERSION`.

```bash
docker image inspect --format '{{ index .Config.Labels "org.opencontainers.image.revision" }}' IMAGEN
```

Mediciones de `docker image ls` recuperadas del laboratorio en `api-tareas2`.

| Base | Espacio en disco | Tamaño del contenido | Evidencia |
| --- | ---: | ---: | --- |
| `python:3.12` | 1,61 GB | 414 MB | [Build con la base completa](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46346143688) |
| `python:3.12-slim` | 188 MB | 45,5 MB | [Build con slim](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46346013719) |

Se usa `python:3.12-slim` porque incluye el runtime necesario para la API y ocupa menos espacio.

### Exclusiones de Docker

| Entrada en `.dockerignore` | Qué evita al enviar el contexto de build |
| --- | --- |
| `.git` | Enviar el historial y los metadatos del repositorio. |
| `.github` | Enviar la configuración de Actions que la API no usa. |
| `.venv` | Enviar las dependencias y los binarios del entorno local. |
| `venv` | El mismo problema para un entorno local con ese nombre. |
| `**/__pycache__` | Enviar carpetas de caché de Python en cualquier nivel. |
| `**/*.pyc` | Enviar bytecode generado localmente, posiblemente de otra versión de Python. |
| `.pytest_cache` | Enviar resultados temporales de pytest. |
| `.ruff_cache` | Enviar caché de análisis estático. |
| `.coverage` | Enviar datos locales de cobertura. |
| `htmlcov` | Enviar el informe HTML de cobertura. |
| `reportes` | Enviar JUnit y otros resultados de las pruebas. |
| `tests` | Enviar pruebas y fixtures, que se usan en CI. |
| `docs` | Enviar documentación que el contenedor no necesita. |
| `.env` | Enviar configuración local y posibles secretos a Docker. |

### Recuperación de una versión estable

Si una imagen nueva falla en staging, producción queda bloqueada. Para probar una versión conocida, abre **Actions → Rollback → Run workflow** desde `main` e introduce el SHA completo de una imagen que ya haya pasado staging y esté publicada en GHCR. El job levanta esa imagen en staging y ejecuta el smoke test. Verifica que `/version` muestre el SHA elegido. Para corregir `main`, lleva el arreglo o el revert por un pull request y deja que el pipeline vuelva a promover la imagen.
