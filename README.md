# Cuando Lavo: Backend

API y formularios web para organizar los lavados de un lavadero familiar: registra casas, usuarios y lavados por fecha y turno. Está hecho con **Flask** y **SQLite**.

## Funcionalidades

- Alta de casas y usuarios
- Registro de lavados (fecha, turno y detalles)
- Historial de lavados con nombre de usuario y casa
- Listado de usuarios y login (pide contraseña solo al rol `Admin`)

## Estructura

```
├── app/
│   ├── app.py          # Factory create_app()
│   ├── models.py       # Conexión SQLite y creación de tablas
│   ├── routes.py       # Endpoints
│   ├── utils.py        # siguiente_turno() (todavía sin ruta)
│   └── templates/      # Vistas HTML
├── instance/
│   └── lavadero.db     # Base de datos SQLite
├── utilidades/         # SQL auxiliar
├── requirements.txt
├── run.py
├── wsgi.py
├── Procfile
└── arrancar server.bat
```

## Instalación

Necesitás Python 3.

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install Flask gunicorn
```

> `requirements.txt` (guardado en UTF-16) incluye muchos paquetes que el código no importa, como TensorFlow, OpenCV o FastAPI. Para este backend alcanza con Flask, y Gunicorn para producción en Linux.

## Ejecución

Desde la raíz del repo:

```bash
flask --app app.app run
```

El servidor queda en `http://127.0.0.1:5000`. Para acceder desde otros dispositivos de la red, agregá `--host 0.0.0.0`. Hacelo solo en una red de confianza (ver [Seguridad](#seguridad)).

> `python run.py` y `wsgi.py` **no funcionan en el estado actual**: hacen `from app import create_app`, pero falta `app/__init__.py`. Además, `run.py` tiene fija la IP `192.168.0.122` y activa el modo debug. `arrancar server.bat` ejecuta `run.py` desde `C:\ServidorFlask`.

## Base de datos

La base está en `instance/lavadero.db`. Al iniciar, la app crea las tablas que no existan.

| Tabla | Columnas |
|---|---|
| `casas` | `id`, `nombre` |
| `usuarios` | `id`, `nombre`, `id_casa`, `rol`*, `password`* |
| `lavados` | `id`, `id_casa`, `id_usuario`, `fecha`, `turno`, `detalles` |

\* `init_db()` **no crea** `rol` ni `password`. La base incluida en el repo ya las tiene, pero en una base nueva `/usuarios` y `/usuarios/login` fallan hasta que las agregues:

```sql
ALTER TABLE usuarios ADD COLUMN rol VARCHAR(30);
ALTER TABLE usuarios ADD COLUMN password VARCHAR(20);
```

No hay un endpoint para asignar rol o contraseña; se hace directamente en la base:

```sql
UPDATE usuarios SET rol = 'Admin', password = 'tu-contraseña' WHERE id = 1;
```

Para reiniciar el contador de IDs de una tabla (ver `utilidades/`):

```sql
UPDATE sqlite_sequence SET seq = 0 WHERE name = 'nombreTabla';
```

Esto no borra registros. Con `AUTOINCREMENT`, si la tabla todavía tiene filas, el próximo ID sigue a partir del más alto.

## Endpoints

| Método | Ruta | Descripción | Respuesta |
|---|---|---|---|
| GET | `/` | Inicio. Con `Accept: application/json` sirve para probar la conexión | HTML / JSON |
| GET | `/crear_casa` | Formulario de casa | HTML |
| POST | `/casas` | Crea una casa | HTML |
| GET | `/crear_usuario` | Formulario de usuario | HTML |
| POST | `/crearusuario` | Crea un usuario | HTML |
| GET | `/crear_lavado` | Formulario de lavado | HTML |
| POST | `/lavados` | Registra un lavado | JSON |
| GET | `/mostrarlavados` | Historial de lavados | JSON |
| GET | `/usuarios` | Lista usuarios, **incluidas sus contraseñas** | JSON |
| POST | `/usuarios/login` | Login (solo acepta JSON) | JSON |

### Ejemplos

Los ejemplos usan sintaxis de Bash.

**Crear una casa**

```bash
curl -X POST http://127.0.0.1:5000/casas \
  -H "Content-Type: application/json" \
  -d '{"nombre": "Casa Demo"}'
```

**Crear un usuario**

```bash
curl -X POST http://127.0.0.1:5000/crearusuario \
  -H "Content-Type: application/json" \
  -d '{"nombre": "Ana", "id_casa": 1}'
```

**Registrar un lavado**

```bash
curl -X POST http://127.0.0.1:5000/lavados \
  -H "Content-Type: application/json" \
  -d '{"id_casa": 1, "id_usuario": 1, "fecha": "2026-11-30", "turno": "noche", "detalles": "Ropa blanca"}'
```

Los formularios usan los turnos `mediodia` y `noche`, pero la API no valida este valor. Si falla la inserción, `/lavados` devuelve `"ok": false` con estado HTTP 200, así que el cliente tiene que revisar el campo `ok`. Lo mismo pasa con los errores de `/mostrarlavados` y `/usuarios`.

**Respuesta de `GET /mostrarlavados`**

```json
{
  "ok": true,
  "lavados": [
    {
      "id": 1,
      "usuario": "Ana",
      "casa": "Casa Demo",
      "fecha": "2026-11-30",
      "turno": "noche",
      "detalles": "Ropa blanca"
    }
  ]
}
```

**Login**

```bash
curl -X POST http://127.0.0.1:5000/usuarios/login \
  -H "Content-Type: application/json" \
  -d '{"id_usuario": 1, "password": "tu-contraseña"}'
```

El login no genera sesión ni token, y los demás endpoints no exigen autenticación.

## Despliegue

El `Procfile` actual (`gunicorn app:create_app`) no funciona con la estructura del repo. La línea que corresponde a esta estructura es:

```
web: gunicorn "app.app:create_app()" --bind 0.0.0.0:$PORT
```

Antes de publicar el servicio, resolvé los puntos de [Seguridad](#seguridad). Tené en cuenta también que, en plataformas con disco efímero, los cambios en SQLite se pierden al reiniciar o redesplegar.

## Seguridad

En su estado actual, **no conviene exponer este backend a internet**:

- `GET /usuarios` devuelve las contraseñas sin autenticación.
- Las contraseñas se comparan y guardan en texto plano.
- Cualquiera con acceso al servidor puede crear casas, usuarios y lavados.
- Los usuarios sin rol `Admin` inician sesión solo con su ID.
- `instance/lavadero.db` está incluida en el repo y puede contener datos reales.

## Problemas conocidos

- El formulario de `/crear_usuario` envía a `/usuarios` (solo GET) y devuelve error 405. Debería enviar a `/crearusuario`.
- `/lavados` desde el formulario falla si `detalles` queda vacío, porque el código intenta leer la petición como JSON.
- El enlace "Próximo turno" del inicio apunta a `/proximo_turno/1`, que no existe (404).
- `siguiente_turno()` se importa, pero no se usa. Tal como está, solo considera usuarios con lavados previos y requiere `sqlite3.Row`.
- `lavadocreado.html` y `mostrarlavados.html` no se usan.
