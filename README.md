# Sistema Web de Supermercado

Prototipo académico desarrollado por **Javier Vasquez y Christian Jimenez** para facilitar la consulta y localización de productos dentro de un supermercado. Permite conocer sus precios, disponibilidad y pasillo, junto con una fotografía referencial de ubicación.

El catálogo es público. El mantenimiento utiliza cuentas de Reponedor y Jefatura, con permisos verificados en el servidor.

## Arquitectura y versión

La V30 conserva la migración a Railway realizada en la V29. Django se ejecuta localmente y la base de datos MySQL 8.4.13 está alojada en Railway. La aplicación se conecta por el proxy TCP público de Railway con cifrado TLS. Las fotografías se guardan en el equipo que ejecuta Django y el plano se sirve como recurso estático.

La V30 incluye la configuración de Railway descrita en esta guía. Si trabajas con una revisión anterior, comprueba que `supermercado_web/settings.py` lea `MYSQL_SSL_MODE` y lo pase como `ssl_mode` a MySQL antes de conectarte a Railway. [Repositorio público Supermercado-web](https://github.com/javier1526/Supermercado-web).

## Tecnologías

- Python 3.14.7 y Django 6.1.1.
- MySQL 8.4.13 en Railway y controlador mysqlclient. Compatible también con MySQL 8.4 local.
- Bootstrap 5.3.8 local, HTML, CSS y JavaScript.
- Pillow para imágenes, python-dotenv para variables de entorno y tzdata en Windows.

Las dependencias están fijadas en `requirements.txt`. La aplicación utiliza español de Chile y la zona horaria `America/Santiago`.

## Funcionalidades

| Perfil | Funciones |
| --- | --- |
| Cliente | Búsqueda por nombre o marca, hasta tres sugerencias, categorías y carruseles, ordenamiento por nombre A–Z o precio ascendente, fichas con precio en CLP y stock, pasillo, fotografía y fecha de ubicación, productos por pasillo y plano general cuando esté configurado. |
| Reponedor | Acceso por RUT y contraseña, registro de productos pendientes sin precio, actualización de stock, pasillo y fotografía, y consulta de última actualización de ubicación. |
| Jefatura | Revisión, aprobación o rechazo de pendientes; sugerencia editable de precio desde referencias CSV; actualización de precio normal y stock; desactivación lógica y consulta de última actualización de ubicación. |
| Django Admin | Gestión de cuentas y perfiles, categorías y pasillos, consulta e importación de precios de referencia. Estas operaciones están reservadas a superusuarios activos. |

Solo los productos Activos son públicos. Con stock cero permanecen visibles y muestran **Sin stock**. Las categorías y pasillos vacíos siguen disponibles.

Actualmente no incluye gestión de ofertas ni horarios de atención. Tampoco realiza ventas, compras, reservas o pagos.

## Instalación en Windows

### 1. Requisitos y clonación

Instala Python 3.14.7 de 64 bits y Git. Para usar Railway, necesitas acceso a un servicio MySQL con proxy TCP público. Para la alternativa local, instala MySQL Community Server 8.4 y mantén el servicio en ejecución. Si ya tienes la carpeta V30, abre PowerShell en ella y pasa al entorno virtual.

```powershell
git clone https://github.com/javier1526/Supermercado-web.git
Set-Location Supermercado-web
python --version
```

### 2. Entorno virtual y dependencias

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --only-binary=:all: -r requirements.txt
python -m pip check
```

Si PowerShell bloquea la activación, utiliza `.\.venv\Scripts\python.exe` en lugar de `python` en los siguientes comandos. No necesitas cambiar la política de ejecución del equipo.

### 3. MySQL existente o nuevo

Si recibiste acceso a una base existente, usa su nombre y las credenciales asignadas. Para la base migrada a Railway, toma el dominio y el puerto de **Networking → Public Access / TCP Proxy** del servicio MySQL, o de la conexión pública `MYSQL_PUBLIC_URL`. Guarda por separado el host y el puerto. El dominio privado y el puerto interno del contenedor no son el destino del cliente local. [Conexión externa a MySQL en Railway](https://docs.railway.com/databases/mysql#connecting-externally).

Si vas a partir de cero en Railway, provisiona un servicio MySQL separado y utiliza la base, la cuenta y el proxy público de ese servicio. Para crear una base nueva **en MySQL local**, accede con una cuenta administradora. El parámetro `--password` solicita la clave de forma interactiva.

```powershell
mysql --host=127.0.0.1 --user=root --password
```

En la consola de MySQL, este ejemplo prepara el esquema local y una cuenta exclusiva. Si ya tienes una cuenta de aplicación, omite `CREATE USER`, conserva sus credenciales y ajusta el nombre de usuario del `GRANT`.

```sql
CREATE DATABASE IF NOT EXISTS supermercadoweb CHARACTER SET utf8mb4;
CREATE USER 'supermercado_app'@'127.0.0.1' IDENTIFIED BY RANDOM PASSWORD;
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP, REFERENCES
ON supermercadoweb.* TO 'supermercado_app'@'127.0.0.1';
```

Guarda de forma privada la contraseña que MySQL genera al crear la cuenta. Django usa la cuenta de aplicación y `root` queda reservado para tareas administrativas.

### 4. Variables de entorno

Si la carpeta todavía no contiene `.env`, copia la plantilla y genera una clave local.

```powershell
if (-not (Test-Path -LiteralPath .env)) {
    Copy-Item -LiteralPath .env.example -Destination .env
    python -c "from dotenv import set_key; from secrets import token_urlsafe; set_key('.env', 'DJANGO_SECRET_KEY', token_urlsafe(48))"
}
```

Completa `.env` localmente en UTF-8:

| Variable | Railway | MySQL local |
| --- | --- | --- |
| `DJANGO_SECRET_KEY` | Clave privada de Django. | Clave privada de Django. |
| `DJANGO_DEBUG` | `0` para la demostración, `1` para depuración local. | Igual que en Railway. |
| `DJANGO_ALLOWED_HOSTS` | `localhost,127.0.0.1,[::1]`, porque Django se ejecuta localmente. | Igual que en Railway. |
| `MYSQL_NAME` | Nombre de la base del servicio (`MYSQLDATABASE`). | `supermercadoweb` en el ejemplo SQL. |
| `MYSQL_USER` | Usuario MySQL autorizado del servicio (`MYSQLUSER` si usas la cuenta provista). | `supermercado_app` en el ejemplo SQL. |
| `MYSQL_PASSWORD` | Contraseña del usuario MySQL elegido. | Contraseña de la cuenta local. |
| `MYSQL_HOST` | Dominio público del proxy TCP, sin protocolo ni puerto. | `127.0.0.1`. |
| `MYSQL_PORT` | Puerto externo asignado por el proxy TCP. | `3306`, o el puerto local configurado. |
| `MYSQL_SSL_MODE` | `REQUIRED`. | `PREFERRED`, valor predeterminado si se omite. |

`REQUIRED` exige una conexión cifrada y falla si no puede establecerla. Este modo no verifica la identidad del servidor mediante certificados. `PREFERRED` intenta usar TLS cuando el servidor lo ofrece y admite la conexión sin cifrado en el entorno local. [Modos de cifrado de MySQL 8.4](https://dev.mysql.com/doc/refman/8.4/en/using-encrypted-connections.html#using-encrypted-connections-client-side).

En `.env`, puedes poner la contraseña entre comillas simples. Dentro de ellas, escribe una barra inversa literal como `\\` y una comilla simple como `\'`. Las variables del proceso tienen prioridad sobre el archivo. Mantén las credenciales en el entorno local y conserva `.env.example` sin secretos.

### 5. Verificar la conexión y preparar una base nueva

Desde el entorno virtual, verifica la conexión de Django, consulta la versión del servidor y comprueba el estado de las migraciones sin aplicarlas.

```powershell
python manage.py check --database default
python manage.py shell -c "from django.db import connection; c = connection.cursor(); c.execute('SELECT VERSION()'); print(c.fetchone()[0]); c.execute('SHOW SESSION STATUS LIKE %s', ['Ssl_cipher']); print(c.fetchone()[1] or 'Sin cifrado'); c.close()"
python manage.py showmigrations --database default
```

En Railway, la consulta de la sesión debe mostrar un cifrador. En una base ya preparada, `[X]` indica las migraciones aplicadas. Si alguna aparece pendiente de forma inesperada, revisa la versión del código y el esquema seleccionado antes de ejecutar cambios. En la base migrada, reutiliza las cuentas y los datos existentes.

Solo sobre una base nueva destinada al prototipo, aplica las migraciones y crea un superusuario si todavía no existe uno.

```powershell
python manage.py migrate
python manage.py createsuperuser
```

El último comando solicita las credenciales interactivamente. El superusuario administrativo puede utilizar un nombre convencional y no necesita un perfil de tienda.

### 6. Ejecución local

```powershell
python manage.py runserver 127.0.0.1:8000 --insecure
```

Usa `--insecure` exclusivamente para servir los recursos estáticos durante una demostración local con `DEBUG=0`. Si utilizas `DEBUG=1` para depurar localmente, puedes omitirlo. El servidor web escucha en `127.0.0.1`.

| Acceso | Dirección |
| --- | --- |
| Cliente | http://127.0.0.1:8000/ |
| Categorías | http://127.0.0.1:8000/categorias/ |
| Ubicación, plano y pasillos | http://127.0.0.1:8000/ubicacion/ |
| Personal | http://127.0.0.1:8000/personal/ |
| Django Admin | http://127.0.0.1:8000/admin/ |

## Datos iniciales y transferencia

Los pasos de creación y carga corresponden a una instalación nueva. En la base migrada conserva las categorías, pasillos, cuentas y referencias existentes. El CSV ficticio es para demostración y su importación puede actualizar referencias con códigos coincidentes.

### Supermercado, categorías y pasillos

En una base recién creada, carga la fixture incluida:

```powershell
python manage.py loaddata datos_minimos_k02
```

Crea un supermercado, una categoría inicial y los pasillos 1 y 2; no crea cuentas ni productos. Úsala solo sobre una base nueva: recargar una fixture con identificadores existentes puede sobrescribir datos.

En **Admin → Catalogo → Categorias** y **Pasillos** puedes mantener estos datos. Los pasillos se asocian al primer supermercado por ID, también utilizado por las consultas públicas. Los registros utilizados están protegidos contra eliminación. Un pasillo con ubicaciones asociadas no puede renumerarse administrativamente; los traslados corresponden al Reponedor.

### Cuentas de personal

En **Admin → Usuarios → Añadir usuario**, completa el RUT en Nombre de usuario, el nombre del trabajador, su perfil y la contraseña confirmada. Repite el procedimiento con distintos RUT para Reponedor y Jefatura.

Se normalizan los RUT con o sin puntos y guion y se guardan contraseñas mediante hash. Las cuentas ficticias no exigen validación matemática del dígito verificador. Los trabajadores no reciben privilegios de Admin automáticamente; ingresan por `/personal/`.

### Precios de referencia

El [CSV ficticio de ejemplo](ejemplos/precios_referencia_ficticios.csv) contiene 12 referencias sin datos personales. Un superusuario puede importarlo desde **Admin → Catalogo → Precio referencias → Importar CSV**. El formulario admite hasta **1 MiB** y muestra las referencias nuevas y existentes procesadas.

También puedes utilizar la terminal:

```powershell
python manage.py importar_precios ejemplos/precios_referencia_ficticios.csv
```

El archivo debe estar en UTF-8, con o sin BOM, y tener exactamente el encabezado `codigo_barras,precio_referencia`. Los códigos son texto de hasta 32 caracteres; los precios, enteros positivos en CLP sin separadores ni decimales.

Se valida todo antes de guardar y la carga es atómica. Ante un error, corrige el archivo y vuelve a seleccionarlo. Los códigos nuevos crean referencias y los existentes actualizan su referencia sin duplicarse. La importación no crea productos ni modifica precios definitivos.

Jefatura puede conservar, borrar o reemplazar la sugerencia y aprobar con un precio válido. Rechazar no requiere precio ni motivo.

### Productos, fotografías y plano

Registra productos como Reponedor y apruébalos como Jefatura para incorporarlos al catálogo. MySQL guarda las rutas de las fotografías, mientras que los archivos se almacenan en `media/` en el equipo que ejecuta Django. Para transferir una instalación, restaura por separado el respaldo de `media/` correspondiente a la base de datos, conservando la estructura y los nombres de archivo. La base migrada y el clon por sí solos no recuperan estas fotografías.

Los recursos estáticos de la aplicación están en `catalogo/static/` y `personal/static/`. El almacenamiento no relacional en la nube queda como propuesta de mantención evolutiva.

El plano es opcional: coloca una imagen real en `catalogo/static/catalogo/planos/` y configura `Supermercado.plano_general`, mediante el ORM en `python manage.py shell`, con una ruta estática relativa como `catalogo/planos/plano_general.png`. No admite rutas absolutas ni URLs externas. Sin recurso válido se muestra **Plano general no disponible por el momento**.

## Pruebas automatizadas

Ejecuta las pruebas desde una configuración independiente que apunte a una instancia MySQL de pruebas, por ejemplo una instancia local destinada a ese fin. Usa credenciales limitadas al entorno de pruebas y revisa el destino efectivo de `MYSQL_HOST`, `MYSQL_PORT` y `MYSQL_NAME` antes de ejecutar `test`. Nunca uses la conexión operativa de Railway ni una base con datos de operación.

Django crea y elimina un esquema prescindible llamado `MYSQL_NAME` seguido de `pruebas`. Por ejemplo, si `MYSQL_NAME=supermercadoweb` en una instancia local aislada, concede estos permisos al usuario de pruebas en esa instancia.

```sql
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP, REFERENCES
ON supermercadowebpruebas.* TO 'supermercado_app'@'127.0.0.1';
```

```powershell
python manage.py test --noinput
python manage.py check --database default
python manage.py makemigrations --check --dry-run
```

Reserva ese esquema exclusivamente para pruebas. Si cambias `MYSQL_NAME` o el usuario, ajusta los permisos del esquema correspondiente. Las fotografías y cargas CSV de prueba utilizan almacenamiento temporal.

## Estructura del proyecto

```text
catalogo/              Productos, categorías, ubicación, referencias y consultas
  fixtures/            Datos mínimos para una instalación nueva
  management/commands/ Importador CSV
  migrations/          Migraciones del catálogo
  static/              Recursos públicos y carpeta del plano
  templates/           Pantallas públicas, de gestión y de Admin
personal/              Autenticación por RUT, perfiles y autorización
  migrations/          Migraciones del personal
  static/              Bootstrap local y estilos compartidos
  templates/           Acceso, paneles y componentes visuales
supermercado_web/      Configuración, rutas, ASGI y WSGI
ejemplos/              CSV ficticio para probar la importación
manage.py              Comandos de Django
requirements.txt       Dependencias fijadas
.env.example           Variables de entorno sin credenciales
```

Las pruebas están en los módulos `tests.py` y `test_*.py` de las aplicaciones. Se incluyen código, migraciones, fixtures y recursos estáticos; quedan fuera las credenciales, fotografías locales, documentación interna y archivos generados.
