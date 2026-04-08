# tesloshop-app
Aprendiz: Fernanda Cadavid

Arquitectura

La aplicación TesloShop se compone de tres servicios principales que se ejecutan en contenedores Docker independientes, orquestados mediante Docker Compose. Estos servicios son:

  Base de datos: utiliza la imagen oficial de PostgreSQL en su versión 14.3. Almacena de forma persistente la información de productos, usuarios y demás datos de la aplicación. Su estado de salud es verificado periódicamente mediante la herramienta pg_isready.

  Backend: desarrollado con NestJS (Node.js 19). Expone una API REST que gestiona la lógica de negocio, incluyendo autenticación, gestión de productos y ejecución del seed de datos. Este servicio se construye a partir de un Dockerfile multi-etapa que permite dos modos de operación: desarrollo (con recarga automática de código gracias a un volumen montado) y producción (con una imagen reducida que solo incluye el código compilado y las dependencias de producción).

  Frontend: implementado con Angular (Node.js 20 para la compilación) y servido mediante Nginx. La imagen final no contiene Node, únicamente los archivos estáticos generados tras la compilación y el servidor web Nginx, lo que reduce significativamente su tamaño. La configuración de Nginx incluye reglas de enrutamiento para aplicaciones de una sola página (SPA), cacheo de recursos estáticos y un proxy inverso que redirige las peticiones a la API hacia el servicio backend, evitando así problemas de CORS.

Los tres contenedores se comunican a través de una red interna de tipo bridge llamada teslo-network. Los nombres de servicio (db, backend, frontend) actúan como nombres de host dentro de esta red, permitiendo la resolución de direcciones entre contenedores. Los datos de la base de datos se conservan mediante un volumen Docker llamado postgres-data, lo que garantiza la persistencia incluso después de detener o eliminar los contenedores.

El flujo de peticiones típico es el siguiente: el usuario accede al frontend a través del puerto 80 del host. El navegador solicita los archivos HTML, CSS y JavaScript que Nginx sirve desde /usr/share/nginx/html. Cuando la aplicación Angular necesita comunicarse con la API, realiza peticiones a rutas que comienzan con /api. Nginx, mediante la configuración de proxy, intercepta dichas peticiones y las reenvía al contenedor backend en su puerto interno 3000. El backend procesa la solicitud, consulta o modifica la base de datos (conectándose al contenedor db en el puerto 5432) y devuelve la respuesta a Nginx, quien finalmente la entrega al navegador. Este diseño elimina la necesidad de configurar CORS, ya que desde la perspectiva del navegador todas las peticiones se realizan al mismo origen (el servidor Nginx).
Pasos de ejecución

Para poner en funcionamiento el entorno completo se deben seguir los pasos que se enumeran a continuación. Se asume que el sistema operativo dispone de Docker y Docker Compose instalados y que el demonio de Docker se encuentra en ejecución.

- Clonar el repositorio del código fuente desde la dirección proporcionada:

    https://github.com/DEV-SENA-TRAINING/tesloshop-app.git
  
- Crear el archivo de variables de entorno a partir de la plantilla proporcionada:

    cp .env.example .env

- Ubicarse en la raíz del proyecto y otorgar permisos de ejecución a los scripts de control:
  
    chmod +x start.sh stop.sh
  
- Iniciar la aplicación mediante el script de inicio o directamente con Docker Compose:
  
    ./start.sh
  
- O bien:
  
    docker compose up --build -d

(La primera ejecución descargará las imágenes base y construirá las imágenes personalizadas, lo cual puede tomar varios minutos.)

- Verificar que los tres contenedores se encuentren en estado operativo:
  
    docker compose ps
  
(Los servicios db, backend y frontend deben mostrar el estado Up o running.)

- Ejecutar el proceso de seed para poblar la base de datos con datos de prueba. Esto se logra realizando una petición GET al endpoint /api/seed:
  
    curl http://localhost:3000/api/seed
  
  (La respuesta esperada es el texto "SEED EXECUTED")
  
- Abrir un navegador web y acceder a las siguientes direcciones para validar el funcionamiento:
  
    Aplicación frontend: http://localhost

    API REST: http://localhost:3000/api

    Documentación Swagger: http://localhost:3000/api/docs
  
- Para detener la ejecución de todos los contenedores sin eliminar los datos almacenados, ejecutar:
  
    ./stop.sh

- Si se desea eliminar también los volúmenes (incluyendo la base de datos), utilizar:
  
     docker compose down -v
  

  Explicación de servicios

A continuación se describe la función y configuración relevante de cada servicio definido en el archivo docker-compose.yml.


Servicio db


  Imagen: postgres:14.3

  Puerto publicado: el definido en POSTGRES_PUBLISH_PORT (por defecto 5432) mapeado al puerto interno 5432.

  Variables de entorno: POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB; todas tomadas del archivo .env.

  Volumen: postgres-data montado en /var/lib/postgresql/data para persistencia.

  Healthcheck: verifica la disponibilidad del servicio mediante pg_isready cada 10 segundos. El backend espera a que la base de datos esté saludable antes de iniciarse.
  

Servicio backend


  Contexto de construcción: carpeta ./teslo-shop.

  Etapa de construcción: controlada por la variable STAGE (valor dev para desarrollo con hot-reload, prod para producción).

  Puerto publicado: BACKEND_PUBLISH_PORT (por defecto 3000) mapeado al puerto interno PORT (3000).

  Variables de entorno: recibe todas las configuraciones necesarias para conectar a la base de datos (DB_HOST, DB_PORT, DB_USERNAME, DB_PASSWORD, DB_NAME), así como la configuración de JWT y la URL de la API.

  Volúmenes: monta el código fuente local ./teslo-shop en /app para permitir la recarga automática en desarrollo. Además, define un volumen anónimo para /app/node_modules a fin de evitar conflictos con las dependencias del host.

  Dependencia: requiere que el servicio db esté saludable antes de iniciarse.

  Comando: en modo desarrollo, sobrescribe el CMD del Dockerfile con yarn start:dev para activar la recarga en caliente.
  

Servicio frontend


  Contexto de construcción: carpeta ./angular-tesloshop.

  Puerto publicado: FRONTEND_PUBLISH_PORT (por defecto 80) mapeado al puerto interno 80 del contenedor Nginx.

  Dependencia: se inicia después del servicio backend (no espera a que esté saludable, solo a que esté en ejecución).

  Configuración personalizada: incluye el archivo nginx.conf que define el comportamiento del servidor web, incluyendo el proxy inverso hacia el backend.
  

Este diseño modular permite escalar, actualizar o depurar cada componente de manera independiente, al tiempo que simplifica la ejecución del entorno completo en cualquier máquina que disponga de Docker.

- Contenido del archivo .env (valores sensibles ocultos)

  <img width="616" height="567" alt="env" src="https://github.com/user-attachments/assets/b0a96a61-7062-4572-a3e5-19508587ccfb" />
  
-  Construcción e inicio de contenedores

<img width="861" height="154" alt="imagen" src="https://github.com/user-attachments/assets/985d44be-518e-493e-b20c-abc286939374" />

- Estado de los servicios
  
<img width="900" height="166" alt="contenedores" src="https://github.com/user-attachments/assets/74412556-4a59-4807-8726-ea561310e293" />

- Logs del backend
  
<img width="952" height="43" alt="imagen" src="https://github.com/user-attachments/assets/6aa44456-64cb-42d4-b787-7da447ffe564" />

- Ejecución del seed

<img width="471" height="100" alt="imagen" src="https://github.com/user-attachments/assets/f713f4bd-71e6-4202-b70e-af4a4b724039" />

<img width="749" height="35" alt="imagen" src="https://github.com/user-attachments/assets/6bd14370-b300-4ea6-873f-f92e8df3b99c" />

- Frontend funcionando

<img width="1340" height="667" alt="front" src="https://github.com/user-attachments/assets/2fff7553-7899-4b30-b659-e6116e22d6f6" />

- Detención de contenedores

<img width="662" height="158" alt="detencion" src="https://github.com/user-attachments/assets/c4fcbd39-7b49-43ee-a807-42441e2d67f7" />

