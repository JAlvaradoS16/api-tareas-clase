# Auditoría del workflow de despliegue

La revisión cubre `despliegue.yml` y `.env` del material T6. Las líneas corresponden al material original.

| Línea | Problema | Riesgo concreto | Corrección propuesta |
| --- | --- | --- | --- |
| `despliegue.yml:4` | El evento `push` carece de filtro de ramas. | Un cambio en una rama de trabajo puede arrancar un despliegue de staging fuera del flujo previsto. | Filtrar los pushes a `main` en el ejemplo corregido. |
| `despliegue.yml:5` | El despliegue se activa con `pull_request_target`. | Un PR externo puede activar pasos del workflow en el contexto del repositorio base, donde hay acceso a credenciales. | Quitar ese evento del despliegue. Las pruebas de PR se ejecutan en el CI de la API con `pull_request`. |
| `despliegue.yml:7` | `write-all` concede permisos de escritura amplios. | Un paso comprometido podría modificar código, paquetes o releases del repositorio. | Conceder únicamente `contents: read` para el checkout. |
| `despliegue.yml:9–10` | `API_TOKEN` está en texto plano y tiene alcance global. | Quien lea el historial puede recuperar el token. Todos los pasos reciben el valor. | Rotar cualquier valor en uso y pasar `secrets.API_TOKEN` al paso que arranca el contenedor. |
| `despliegue.yml:13–15` | El job carece de un environment de GitHub. | Se pierde el control de acceso y el alcance de la configuración por ambiente. | Declarar `environment: staging` y leer su variable y su secreto. |
| `despliegue.yml:16` | Checkout referencia la rama mutable `main` de la acción. | Cambios en la acción pueden alterar lo que se ejecuta sin modificar el workflow. | Fijar el SHA completo de una versión publicada. |
| `despliegue.yml:16–18` | Checkout conserva sus credenciales por defecto. | Un paso posterior con acceso a ellas podría reutilizar el token del job. | Configurar `persist-credentials: false`. |
| `despliegue.yml:18` | Se descarga el código de la rama del PR para construirlo. | Un colaborador externo puede controlar los archivos que Docker procesa en un job privilegiado. | Descargar el commit del push a `main` con el ref predeterminado del evento. |
| `despliegue.yml:22` | `set -x` imprime comandos expandidos. | Las expansiones con credenciales pueden acabar en logs visibles a usuarios con acceso a Actions. | Eliminar el trazado de shell. |
| `despliegue.yml:23` | El paso imprime el token de GitHub. | Se envía una credencial al registro de ejecución y se depende del enmascaramiento de GitHub. | Eliminar esa salida. El ejemplo construye una imagen local y prescinde del registro. |
| `despliegue.yml:24` | El token de la API se imprime en Base64. | Quien vea el registro puede recuperar el valor original. El enmascaramiento puede omitir valores transformados. | Eliminar la impresión y pasar el secreto por nombre de variable al contenedor. |
| `despliegue.yml:25` | `env` vuelca todo el entorno. | Puede registrar credenciales y detalles internos del runner. | Mostrar solo la señal de arranque `token_configurado` de la API. |
| `despliegue.yml:29` | Se interpola el título de un PR directamente en Bash. | Un título controlado por un tercero puede alterar el comando ejecutado por el runner. | Eliminar el paso, que carece de función para el despliegue. |
| `despliegue.yml:32,35` | La imagen usa la etiqueta mutable `latest`. | Se dificulta saber qué revisión se probó o volver a una versión conocida. | Etiquetar con `GITHUB_SHA` y pasarlo como `APP_VERSION`. |
| `despliegue.yml:35` | El contenedor se arranca con un `.env` versionado. | El archivo decide qué configuración recibe el despliegue y conserva el secreto en el historial. | Usar `vars.APP_ENV` y `secrets.API_TOKEN` al arrancar, y excluir `.env` de Git y del contexto Docker. |
| `despliegue.yml:35` | El puerto se publica en todas las interfaces y no hay smoke test. | El servicio queda expuesto fuera del loopback del runner y el job puede marcar éxito aunque la API falle al arrancar. | Publicar el puerto en `127.0.0.1` y ejecutar `scripts/smoke.sh`. |
| `.env:1` | El ambiente está fijado en un archivo versionado usado para desplegar. | Reutilizar ese archivo en otro ambiente puede arrancar la API con una configuración equivocada. | Definir `APP_ENV` en las variables de cada environment. |
| `.env:2` | El archivo contiene `API_TOKEN` en texto plano. | Cualquier persona con acceso al repositorio o a una copia del archivo puede autenticarse en la API si el valor sigue activo. | Rotar e invalidar el valor anterior si se usó, guardar el nuevo en GitHub y volver a desplegar. |
