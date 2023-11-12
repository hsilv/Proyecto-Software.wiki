# Backend
## Login

### POST: `/api/auth/login`
* **body**:
  * _**username**__*_: Nombre de usuario (nickname). 
  * _**password**__*_: Contraseña del usuario.
* **headers**:
  * **Content-Type: application/json**_*_
* **response**:
  * _**Contraseña u Usuario incorrectos**_: Status 203, con `message` de error.
  * _**Sesión correcta**_: Status 200 (OK), con `token` como propiedad de JSON.
  * _**Error de Servidor**_: Status 500 (Internal Server Error), con propiedad `error: true` y `message` del error en el JSON de respuesta.

### POST: `/api/auth/register`
* **body**:
  * _**username**__*_: Nombre de usuario (nickname). 
  * _**email**__*_: Email del usuario.
  * _**name**__*_: Nombre físico del usuario.
  * _**password**__*_: Contraseña del usuario.
  * _**pfp**_: URL de foto de perfil del usuario.
* **headers**:
  * **Content-Type: application/json**_*_
* **response**:
  * _**Usuario ya tomado**_: Status 200, con `error: true` y `message` de error.
  * _**Email ya tomado**_: Status 200, con `error: true` y `message` de error.
  * _**Email y usuario ya tomados**_: Status 200, con `error: true` y `message` de error.
  * _**Body incompleto**_: Status 204, con `error: true` y `message` de error.
  * _**Error de servidor**_: Status 500 (Internal Server Error), con `error: true` y `message` de error en el JSON de respuesta.
  * _**Registro Exitoso**_: Status 201, con `error: false` y `message` que indica que el usuario se creó con éxito.
***
