# ms-articulos

Microservicio de gestión de artículos de bodega del sistema BodegaExpress.
Expone una API REST para crear, consultar, actualizar y eliminar artículos y su
stock, con persistencia en PostgreSQL. Cada operación de escritura queda
registrada en un historial.

## Tecnologías

- Java 17
- Spring Boot 4.1.1 (Spring Web MVC, Spring Data JPA, Jakarta Validation)
- PostgreSQL
- Lombok
- Maven (mediante Maven Wrapper)

## Requisitos previos

| Herramienta | Versión | Notas |
|---|---|---|
| JDK | 17 o superior | La variable `JAVA_HOME` debe apuntar al JDK |
| PostgreSQL | 14 o superior | Servicio en ejecución y accesible |
| Git | Cualquiera reciente | Para clonar el repositorio |
| Postman | Opcional | Para probar la API manualmente |

No es necesario instalar Maven: el repositorio incluye Maven Wrapper (`mvnw` / `mvnw.cmd`).

## Instalación y ejecución local

Los comandos se muestran para Windows (PowerShell). En Linux o macOS, reemplazar
`.\mvnw.cmd` por `./mvnw` y `copy` por `cp`.

### 1. Clonar el repositorio

```powershell
git clone https://github.com/BodegaExpressDuoc/ms-articulos.git
cd ms-articulos
```

### 2. Crear la base de datos

Desde pgAdmin o psql, con un usuario con permisos de creación:

```sql
CREATE DATABASE bodega_articulos;
```

Las tablas `articulos` e `historial_articulos` no se crean manualmente:
Hibernate las crea o actualiza al iniciar la aplicación
(`spring.jpa.hibernate.ddl-auto: update`).

### 3. Configurar las variables de entorno

Las credenciales no se escriben en `application.yaml`; se leen desde variables de
entorno. Para desarrollo local se usa un archivo `.env`, excluido de Git:

```powershell
copy .env.example .env
```

Editar `.env` y completar `ARTICULOS_DB_USERNAME` y `ARTICULOS_DB_PASSWORD`:

| Variable | Obligatoria | Valor por defecto | Descripción |
|---|---|---|---|
| `ARTICULOS_DB_URL` | No | `jdbc:postgresql://localhost:5432/bodega_articulos` | URL JDBC de la base de datos |
| `ARTICULOS_DB_USERNAME` | **Sí** | — | Usuario de PostgreSQL |
| `ARTICULOS_DB_PASSWORD` | **Sí** | — | Contraseña de PostgreSQL |
| `ARTICULOS_ADDRESS` | No | `127.0.0.1` | Dirección de red en la que escucha el servicio |
| `ARTICULOS_PORT` | No | `8082` | Puerto HTTP del servicio |
| `GATEWAY_SECRET` | No | vacío | Secreto que el AWS API Gateway envía en el header `X-Gateway-Secret`. Si está definido, se rechazan con 403 las peticiones que no lo traen (solo se entra por el Gateway). Vacío = no se exige |
| `SQS_COLA_URL` | No | vacío | URL de la cola AWS SQS donde se publica un evento al crear, actualizar o eliminar un artículo. Vacía = no se publica |
| `AWS_REGION` | No | `us-east-1` | Región de AWS de la cola SQS |

Cuando `SQS_COLA_URL` está definida, cada creación, actualización o eliminación
publica (después de confirmar la transacción) un mensaje JSON como:

```json
{"operacion":"ACTUALIZACION","articuloId":7,"nombre":"Caja","stock":2,"fecha":"2026-11-26T12:00:00Z"}
```

Lo consume la Lambda de alerta de stock bajo. Las credenciales de AWS se toman
de la cadena por defecto del SDK (en la EC2, del perfil de instancia
`LabInstanceProfile`). Un error al publicar solo se registra en el log y no
afecta la respuesta de la API.

El archivo se escribe con el formato `NOMBRE=valor`, sin comillas. Spring Boot lo
carga mediante `spring.config.import`, sin dependencias adicionales, y debe
ubicarse en la carpeta desde donde se ejecuta la aplicación (la raíz del
proyecto). Las variables definidas en el sistema operativo tienen prioridad
sobre el archivo.

### 4. Compilar, probar y empaquetar

```powershell
.\mvnw.cmd clean install
```

Ejecuta las pruebas y genera el archivo `target/ms-articulos.jar`.
Las pruebas usan MockMvc y repositorios simulados, por lo que no requieren
PostgreSQL.

### 5. Ejecutar

Con Maven:

```powershell
.\mvnw.cmd spring-boot:run
```

O con el `.jar` generado:

```powershell
java -jar target/ms-articulos.jar
```

El servicio queda disponible en `http://localhost:8082/api/v1/articulos`.
Para detenerlo, usar `Ctrl+C`.

## Estructura del proyecto

```text
src/main/java/cl/duoc/bodegaexpress/articulos/
├── MsArticulosApplication.java   Punto de entrada de la aplicación
├── controller/                   Endpoints REST
├── service/                      Lógica de negocio y transacciones
├── repository/                   Acceso a datos con Spring Data JPA
└── model/                        Entidades JPA (Articulo, HistorialArticulo)
```

## API

URL base: `http://localhost:8082/api/v1/articulos`

| Método | Ruta | Descripción | Respuesta |
|---|---|---|---|
| GET | `/api/v1/articulos` | Lista todos los artículos | `200` |
| GET | `/api/v1/articulos/{id}` | Obtiene un artículo | `200`; `404` si no existe |
| POST | `/api/v1/articulos` | Crea un artículo | `201` con cabecera `Location` |
| PUT | `/api/v1/articulos/{id}` | Reemplaza los datos de un artículo | `200`; `404` si no existe |
| DELETE | `/api/v1/articulos/{id}` | Elimina un artículo | `204`; `404` si no existe |

POST y PUT requieren `Content-Type: application/json`:

```json
{
  "nombre": "Caja",
  "descripcion": "Caja mediana",
  "precio": 2500.50,
  "stock": 10
}
```

- Todos los campos son obligatorios.
- El precio y el stock no pueden ser negativos; el precio admite hasta dos decimales.
- El `id` lo genera la base de datos.
- Los datos inválidos devuelven `400 Bad Request`.

### Formato de errores

Los errores se devuelven en formato
[ProblemDetail (RFC 9457)](https://www.rfc-editor.org/rfc/rfc9457), con el
código HTTP y un mensaje descriptivo. En los errores de validación se indica cada campo rechazado:

```json
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "Los datos enviados no son válidos",
  "instance": "/api/v1/articulos",
  "errores": {
    "nombre": "El nombre es obligatorio"
  }
}
```

### Historial

Cada creación, actualización y eliminación guarda una copia del artículo en la
tabla `historial_articulos`, con el tipo de operación (`CREACION`,
`ACTUALIZACION`, `ELIMINACION`) y la fecha. El historial se conserva aunque el
artículo se elimine.

## Pruebas manuales

1. Iniciar el servicio (paso 5).
2. Enviar un POST a `http://localhost:8082/api/v1/articulos` con el JSON de ejemplo
   (en Postman: **Body → raw → JSON**) y guardar el `id` de la respuesta.
3. Consultar con GET `/api/v1/articulos` y GET `/api/v1/articulos/{id}`.
4. Modificar con PUT `/api/v1/articulos/{id}`.
5. Verificar los datos en PostgreSQL:

   ```sql
   SELECT * FROM articulos ORDER BY id;
   SELECT * FROM historial_articulos ORDER BY id;
   ```

6. Eliminar con DELETE `/api/v1/articulos/{id}`; un GET posterior devuelve `404`.
7. Enviar un POST con el nombre vacío o un stock negativo para obtener `400`.

## Pruebas con Postman

El repositorio incluye la colección
[`postman/ms-articulos.postman_collection.json`](postman/ms-articulos.postman_collection.json).

1. En Postman, seleccionar **File → Import** y elegir el archivo de la colección.
2. Iniciar el servicio (paso 5).
3. Abrir la colección, seleccionar **Run** y ejecutar las peticiones en orden.

Cada petición incluye pruebas automáticas que verifican el código HTTP y el
contenido de la respuesta. La variable `baseUrl` de la colección define la URL
del servicio. La colección crea un artículo de prueba y lo elimina al final.

## Docker

El `Dockerfile` es multi-stage:

1. **Compilación:** `maven:3.9.9-eclipse-temurin-17` descarga las dependencias
   (en una capa que queda en caché) y genera el jar.
2. **Ejecución:** `eclipse-temurin:17-jre-alpine`, solo con el JRE y el jar, y
   con un usuario sin privilegios (`app`). Expone el puerto 8082.

```bash
docker build -t ms-articulos:local .
```

Para levantarlo junto con PostgreSQL y los demás servicios se usa el
`docker-compose.yml` de
[bodegaexpress-infra](https://github.com/BodegaExpressDuoc/bodegaexpress-infra).

## CI/CD y versiones

El workflow [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml) (GitHub Actions):

| Evento | Jobs |
|---|---|
| Push a `develop` o pull request hacia `main` | `build-test`: compila y ejecuta las pruebas (`mvnw verify`) |
| Push a `main` (merge del pull request) | `build-test` y luego `deploy` |

El job `deploy`:

1. crea el repositorio `ms-articulos` en Amazon ECR si no existe;
2. construye la imagen y la sube con tres tags: la versión del `pom.xml`
   (por ejemplo `0.2.0`), el sha corto del commit y `latest`;
3. ejecuta en la EC2, mediante AWS Systems Manager (SSM), el script `cicd.sh` de
   bodegaexpress-infra, que descarga la imagen nueva y reinicia solo este servicio.

La rama `main` está protegida: solo cambia mediante pull request desde `develop`.
Cada entrega se marca con un tag anotado en `main`:

| Versión | Tag | Entrega | Cambios principales |
|---|---|---|---|
| 0.1.0 | `v0.1.0` | Evaluación Parcial 2 | CRUD de artículos con PostgreSQL e historial de operaciones |
| 0.2.0 | `v0.2.0` | Evaluación Parcial 3 | Rutas `/api/v1`, eventos de artículos a AWS SQS, Dockerfile, pipeline de despliegue en AWS y acceso solo a través del API Gateway (`FiltroGateway`) |

## Servicios relacionados

| Servicio | Puerto | Ruta base |
|---|---|---|
| ms-usuarios | 8081 | `/api/v1/usuarios` |
| ms-articulos | 8082 | `/api/v1/articulos` |
| ms-busqueda | 8083 | `/api/v1/busqueda` |

ms-busqueda consulta este servicio para resolver las búsquedas de artículos.
