# Laboratorio de prácticas operativas DevOps

<!-- Al terminar, este archivo va al repositorio como docs/diagnostico-logs.md (guía de laboratorio del Tema 7, Parte 4). -->

> **Cómo completar esta plantilla**
>
> Cada texto que está entre los signos **menor que** y **mayor que** se reemplaza por lo que se pide,
> incluidos los dos signos. El resto queda como está.
>
> | Signo | Nombre |
> |:---:|---|
> | `<` | menor que |
> | `>` | mayor que |
>
> Ejemplo, con `mi-usuario` en lugar del usuario de GitHub:
>
> | En la plantilla | Ya completado |
> |---|---|
> | `https://github.com/<usuario>/api-tareas/tree/lab-ops` | `https://github.com/mi-usuario/api-tareas/tree/lab-ops` |
>
> En la vista previa, algunos de esos textos no se muestran, porque se leen como código HTML. En el editor
> siempre se ven.

## 1. Enlaces

| Qué | Enlace |
|---|---|
| Repositorio en el tag `lab-ops` | [Tag lab-ops](https://github.com/JAlvaradoS16/api-tareas-clase/tree/lab-ops) |
| Ejecución completa en verde, con el resumen y el artefacto de logs | [CI/CD de T7](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/47257548591) |
| Ejecución detenida por un quality gate | Pendiente de una ejecución de T7 detenida por lint o cobertura. [Referencia histórica de una prueba fallida en CI](https://github.com/JAlvaradoS16/api-tareas-clase/actions/runs/44652481776). |

## 2. Diagnóstico con logs (casos 1 a 3)

### Caso 1

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
smoke
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Couldn't connect to server
SMOKE FALLO: /health no responde
Container Logs 
ModuleNotFoundError: No module named 'app'
No module named 'app'
[2026-11-01 20:02:54 +0000] [7] [INFO] Worker exiting (pid: 7)
[2026-11-01 20:02:55 +0000] [1] [ERROR] Worker (pid:7) exited with code 3.
[2026-11-01 20:02:55 +0000] [1] [INFO] Control socket listening at /home/appuser/.gunicorn/gunicorn.ctl
[2026-11-01 20:02:55 +0000] [1] [ERROR] Shutting down: Master
[2026-11-01 20:02:55 +0000] [1] [ERROR] Reason: Worker failed to boot.

```

**Causa probable:** El pipeline no logra encontar el module de la app, no se tienen mas detalles 

**Corrección:** Revisando dockerfile se ve que el copiar el app se esta haciendo al path incorrecto comparado al sitio que esta sirviendo 
Cambiamos COPY app/ . por COPY app/ app/ en el Dockerfile

**Control:** Corre el container como parte del pipeline y importar app 

### Caso 2

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
2026-11-01 20:04:27,646 INFO api_tareas Iniciando API de tareas version=dev ambiente=staging token_configurado=si

```

**Causa probable:** Parece que la version y el ambiente tiene un miss match de que servio usa comparado a la que se espera  

**Corrección:** Utilizar la version correcta 

**Control:** Validar que el SHA del commit claze con el sha de la version con el container creado 

### Caso 3

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
2026-11-01 20:04:35,502 INFO api_tareas Iniciando API de tareas version=3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e ambiente=produccion token_configurado=no

```

**Causa probable:** El token no fue configurado correctamente o no se recibio 
**Corrección:** incluir el token o revisar donde se perdion 
**Control:** Agregar al pipeline validacion para no avanzar si no detecta el token 


## 3. Uso de IA

Se utilizo la IA para acelerar al investigacion en los posible controles a agregar 
