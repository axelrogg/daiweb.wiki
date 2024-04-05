Primero que nada, gracias por tu interés en contribuir con la página web de la DAI (daiweb) y con la Escuela de Ingeniería Industrial de la Universidad de Vigo.

## Primeros pasos

### Notas sobre la compatibilidad

>   [!WARNING]
>   El sistema operativo utilizado para todas las guías de la documentación de la daiweb asume que tienes instalado un distro de Linux (por 
    ejemplo, Ubuntu 22.04.x LTS). Si usas otro sistema operativo como Windows o macOS, es tu responsabilidad encontrar una manera adecuada 
    de adaptar los comandos y configuraciones a tu entorno específico. 

Los pasos a continuación te darán una idea general de cómo preparar tu entorno local para la daiweb y los pasos generales para empezar a contribuir.

### Instalar NodeJS y Bun

1.  Instala NodeJS siguiendo los pasos de la [página web oficial](https://nodejs.org/en/download) según tu sistema operativo.
2.  Asegúrate de tener la versión 20.x
    ```bash
    nodejs --version
    ```


### Crear una copia local del repositorio

1.  En tu terminal clona el repositorio utilizando SHH o HTPPS
    ```bash
    # SSH
    git clone git@github.com:axelrogg/daiweb.git

    # HTTPS
    git clone https://github.com/axelrogg/daiweb.git
    ```
1.  Establece un enlace remoto para mantener sincronizado tu fork local con el repositorio original.
    ```bash
    # SSH
    git remote add upstream git@github.com:axelrogg/daiweb.git

    # HTTPS
    git remote add upstream https://github.com/axelrogg/daiweb.git
    ```

1.  Ingresa al directorio daiweb
    ```bash
    cd daiweb
    ```

1.  Crea una nueva rama en la cual realizarás tu trabajo.
    ```bash
    git checkout -b nombre-de-tu-rama
    ```

1.  Ejecuta el siguiente comando para instalar las dependencias y comenzar una vista previa local de tu trabajo.
    ```bash
    # Instala las dependencias del proyecto
    bun install

    # Inicia el servidor en localhost:3000
    bun dev
    ```