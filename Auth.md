***
# Backend
## Login

### POST: `/api/auth/login`
Request POST para intento de inicio de sesión.
* **body**:
  * _**username**_*: Nombre de usuario (nickname). 
  * _**password**_*: Contraseña del usuario.
* **headers**:
  * **Content-Type:*** application/json
* **response**:
  * _**Contraseña u Usuario incorrectos**_: Status 203, con `message` de error.
  * _**Sesión correcta**_: Status 200 (OK), con `token` como propiedad de JSON.
  * _**Error de Servidor**_: Status 500 (Internal Server Error), con propiedad `error: true` y `message` del error en el JSON de respuesta.

## Registro
### POST: `/api/auth/register`
Request POST para intento de registro o creación de un nuevo usuario.
* **body**:
  * _**username**_*: Nombre de usuario (nickname). 
  * _**email**_*: Email del usuario.
  * _**name**_*: Nombre físico del usuario.
  * _**password**_*: Contraseña del usuario.
  * _**pfp**_: URL de foto de perfil del usuario.
* **headers**:
  * **Content-Type:*** application/json
* **response**:
  * _**Usuario ya tomado**_: Status 200, con `error: true` y `message` de error.
  * _**Email ya tomado**_: Status 200, con `error: true` y `message` de error.
  * _**Email y usuario ya tomados**_: Status 200, con `error: true` y `message` de error.
  * _**Body incompleto**_: Status 204, con `error: true` y `message` de error.
  * _**Error de servidor**_: Status 500 (Internal Server Error), con `error: true` y `message` de error en el JSON de respuesta.
  * _**Registro Exitoso**_: Status 201, con `error: false` y `message` que indica que el usuario se creó con éxito.

## Verificación de sesión y datos de sesión
### POST: `/api/auth/check`
Request POST para chequear la validez y expiración de una sesión.
* **body**:
  * Sin body...
* **headers**:
  * **Content-Type:** application/json
  * **Authorization:*** Token de sesión en texto plano aparente.
* **response**:
  * _**Header de autorización vacío o token indefinido**_: Status 400 (Bad Request), con `error: true` y `message` de error.
  * _**Token expirado**_: Status 203 (Non-Authoritative Information), y `message` de error de sesión expirada.
  * _**Token no válido**_: Status 203 (Non-Authoritative Information), con `error: true`, `message` de error de sesión expirada.
  * _**Sesión válida**_: Status 200 (OK), y payload del token (información del usuario) como JSON.
***

# Frontend
## Login
### useSession
Este hook hace referencia al uso de una sesión en sí, diferenciar de la creación, dígase inicio de sesión y chequeo de la misma, retorna por medio de destructuración de objetos:

Se usa de la forma **{propiedades} = useSession()**

* **login(_username, password_):** Función asíncrona para inciar sesión, maneja la consulta al API por cuenta propia. Asimismo si el login es correcto, guardará el token de la sesión en localStorage como `cookapptoken`.
* **checkSession():** Función asíncrona que verifica la validez y expiración de la sesión, maneja la consulta al API por cuenta propia. Asimismo si la sesión es válida, guardará la información en localStorage como `cookappuser`.
* **logged**: Booleano que indica si se posee una sesión activa válida o no.
* **loading**: Indica por medio de un booleano si `login` o `checkSession` están cargando o realizando el request al API.
* **error:** JSON con la información de error de la consulta.
* **logOut():** Función que cierra la sesión actual. Asimismo, borra la información del localStorage.
* **loginError**: JSON con la información de error de la consulta, especificamente para el inicio de sesión, esto contendrá información como "usuario o contraseña incorrectos", etc.
* **userInfo:** JSON con la información del usuario.

## Registro
### useSignUp
Este hook hace referencia al registro o creación de un nuevo usuario, ofrece la función de registro y demás por medio de destructuración de objetos:

Se usa de la forma **{propiedades} = useSignUp()**

* **signUp(_username, password, email, name_):** Función asíncrona que realiza el registro del usuario, maneja la consulta al API por cuenta propia, NO debe de hacerse un await a esperar su respuesta, porque la respuesta estará vacía. Si el registro es correcto, iniciará sesión de forma automática.
* **signUpError:** JSON con la información del error del registro.
* **loading:** Booleano que indica la carga de la consulta.

## SessionContext
Contexto que se propaga por toda la aplicación, contiene información de la sesión y sus métodos en sí, **hereda las mismas propiedades que _useSession()_**

Este contexto fue creado con el fin de evitar inconsistencias en la sesión de la aplicación, o que existan múltiples sesiones activas.

La forma de uso es **{propiedades} = useContext(SessionContext)**
***