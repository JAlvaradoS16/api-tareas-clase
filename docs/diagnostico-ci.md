# Laboratorio de integración continua

Diagnóstico recuperado de [api-tareas2](https://github.com/JAlvaradoS16/api-tareas2/blob/main/diagnostico-ci.md). Las ejecuciones históricas permanecen en el repositorio donde se realizaron.

| Evidencia | Enlace |
| --- | --- |
| Entrega consolidada | [Tag lab-ci](https://github.com/JAlvaradoS16/api-tareas-clase/tree/lab-ci) |
| Pull request bloqueado por una prueba rota | [PR #2](https://github.com/JAlvaradoS16/api-tareas-clase/pull/2) · [CI en rojo](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/44652481776) |
| CI inicial después del merge | [Ejecución verde](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/45915101896) |
| Reporte disponible aun con una prueba fallida | [Ejecución con JUnit](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46322585563) |

## Caso 1 · Falta pytest

El paso `Pruebas` falló con `No module named pytest`. El workflow instalaba `requirements.txt`, que cubre las dependencias de ejecución de la API. Se corrigió instalando `requirements-dev.txt`, que incluye pytest. Para prevenirlo, el script de pruebas se ejecuta en un entorno limpio con el mismo archivo de dependencias en local y en CI. [Fallo](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46324341823) · [Corrección](https://github.com/JAlvaradoS16/api-tareas2/pull/4) · [Verificación](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46324393662)

## Caso 2 · Ruta incorrecta del reporte

El paso de publicación indicó `No files were found with the provided path: reporte/`. El script escribe `reportes/junit.xml`, con plural. Se corrigió la ruta y se configuró la acción para fallar si falta el reporte. Así un cambio de ruta vuelve visible la pérdida del artefacto. [Fallo](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46342902227) · [Corrección](https://github.com/JAlvaradoS16/api-tareas2/pull/6) · [Verificación](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46343782005)

## Caso 3 · Fixture ausente en el runner

`test_carga_las_tareas_de_ejemplo` produjo `FileNotFoundError` para `tests/datos/tareas_ejemplo.json`. Una regla global para los JSON en `.gitignore` impedía versionar la fixture. Se quitó la regla y se incluyó el archivo. Para prevenirlo, se verifica con `git ls-files tests/datos/tareas_ejemplo.json` y se corren las pruebas en un checkout limpio. [Fallo](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46344284022) · [PR con el caso](https://github.com/JAlvaradoS16/api-tareas2/pull/7) · [Verificación](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46345411599)

## Uso de IA

Se usó IA para recrear el entorno de diagnóstico y para consolidar la evidencia y la redacción.
