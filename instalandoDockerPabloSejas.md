
Explicaré en este pequeño documento, el paso a paso de la instalación de Docker en Windows (Gente usuaria ;)). 

## 1. Instalación de Docker en Windows

1. **Descargar Docker Desktop**

   - Ve al sitio oficial de Docker.

   - Haz clic en "Get Docker" para descargar el instalador para Windows (Muy de usuario).

2. **Instalar Docker Desktop**

   - Ejecuta el instalador descargado.

   - Sigue las instrucciones en pantalla.

## 2. ¿Qué es WSL y por qué es necesario para Docker en Windows?

- **Windows Subsystem for Linux (WSL)**:

  - Permite ejecutar un entorno Linux en Windows sin necesidad de virtualización.
  - Docker se beneficia de WSL 2 para ejecutar contenedores con mayor rendimiento, lo que lo hace mejor que la virtualización que conocemos.

## 3. Consultar el Catálogo de Imágenes en Docker

**IMPORTANTE: Toda la documentación esta hecha con "sudo su", en caso de no hacerse asi, tienes que añadir "sudo" antes de todos los comandos escritos**

- Para buscar imágenes disponibles:

  ```bash
  docker search <nombre_imagen>
  ```

## 4. Crear un Contenedor de Ubuntu

- Para crear y ejecutar un contenedor de Ubuntu (los que no somos usuarios lo tenemos de host):

  ```bash
  docker run -it ubuntu
  ```

## 5. Asignar un Nombre a un Contenedor de Ubuntu

- Para nombrar el contenedor:

  ```bash
  docker run -it --name mi-ubuntu ubuntu
  ```

## 6. Instalar la Extensión Portainer

1. **Descargar la imagen de Portainer**:

   ```bash
   docker pull portainer/portainer-ce
   ```

2. **Ejecutar Portainer**:

   ```bash
   docker run -d -p 9000:9000 --name portainer --restart always
   
   -v /var/run/docker.sock:/var/run/docker.sock
   
   portainer/portainer-ce
   ```

## 7. Crear y Asignar un Volumen Persistente

- Para crear un volumen:

  ```bash
  docker volume create mi-volumen
  ```

- Asignar el volumen al contenedor:

  ```bash
  docker run --name mi-ubuntu -it -v mi-volumen:/datos ubuntu
  ```

## 8. Crear un Contenedor HTTPD en el Puerto 8080

- Para crear el contenedor HTTPD y exponer el puerto 8080:

  ```bash
  docker run -d -p 8080:80 httpd
  ```

Hay que tener cuidado ya que este puerto puede dar conflicto ya que es el mismo que usa WordPress.
## 9. Instalar Nano en el Contenedor

1. **Acceder al contenedor**:

   ```bash
   docker exec -it mi-ubuntu bash
   ```

2. **Instalar Nano**:

   ```bash
   apt-get update && apt-get install nano -y
   ```

## 10. Cambiar el Índice del Contenedor Web

- Para editar el archivo `index.html`:

  ```bash
  docker exec -it <nombre_contenedor> bash
  
  nano /usr/local/apache2/htdocs/index.html
  ```

## 11. Comandos y Ejemplos de Uso

### Descargar Imágenes

- **Ejemplos**:

  ```bash
  docker pull ubuntu         # Descarga la imagen oficial de Ubuntu.
  
  docker pull ubuntu:20.04   # En este caso hace lo mismo pero de la versión 20.04 
  ```

### Crear y Ejecutar Contenedores

- **Ejemplos**:

  ```bash
  docker run -it ubuntu    # Iniciar un contenedor de Ubuntu.
  
  docker run -it --name mi-ubuntu ubuntu   # Inicia y, además, le pone nombre.
  
  docker run --name mi-ubuntu -it -v /datos-persistentes ubuntu   # Inicia, pone nombre, y monta un volumen para que los datos de conserven.
  
  docker run --name mi-ubuntu -it -v mi-volumen:/datos ubuntu   # Inicia, pone nombre, y monta un volumen para facilitar la gestión de datos.
  
  docker run -it -v C:\ruta\local:/ruta/en/contenedor ubuntu   # Inicia, monta un directorio de Windows en el contenedor, permitiendo así el poder compartir datos entre el host (de usuarios porque es Windows) y el contenedor.
  ```

### Crear Volúmenes

- **Ejemplo**:

  ```bash
  docker volume create mi-volumen   # Crear volumenes.
  ```

### Consultar Información

- **Comandos**:

  ```bash
  docker ps                   # Enseña en una lista los contenedores en ejecución
  
  docker ps -a                # Enseña una lista de todos los contenedores
  
  docker images               # Enseña una lista de las imágenes disponibles
  ```

### Imágenes Personalizadas

- **Comando**:

  ```bash
  docker commit mi-ubuntu mi-imagen-personalizada  # Subir una imagen personalizada
  ```

### Operaciones con Contenedores

- **Comandos**:

  ```bash
  docker start mi-ubuntu              # Inicia un contenedor detenido
  
  docker exec -it mi-ubuntu bash      # Ejecuta un comando dentro del contenedor
  
  docker start -ai mi-ubuntu          # Inicia y adjunta a un contenedor
  
  docker rm mi-ubuntu                 # Elimina un contenedor
  
  docker container prune              # Elimina todos los contenedores detenidos
  ```
