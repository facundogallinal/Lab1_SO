# Informe de Post-Laboratorio: Git y GitHub

## Introducción

Git es un sistema de control de versiones distribuido que permite rastrear cambios en el código fuente durante el desarrollo de software. Facilita la colaboración entre desarrolladores al mantener un historial de versiones y permitir la fusión de cambios de múltiples fuentes. GitHub, por otro lado, es una plataforma basada en la web que utiliza Git para alojar repositorios remotos, proporcionando herramientas adicionales como seguimiento de issues, pull requests y colaboración en proyectos open-source.

El objetivo de este laboratorio fue familiarizarse con los conceptos básicos de Git y GitHub, incluyendo la inicialización de repositorios, manejo de commits, trabajo con branches y la integración con repositorios remotos. A través de este ejercicio, se busca entender cómo gestionar el ciclo de vida de un proyecto de software de manera eficiente.

## Desarrollo

Durante la realización del laboratorio, seguí los pasos indicados para trabajar con Git localmente y posteriormente integrar con un repositorio remoto en GitHub. A continuación, detallo cada paso realizado, incluyendo los comandos utilizados y una explicación de los mismos. Como ya tenía experiencia previa con Git, muchos de estos conceptos me resultaron familiares, pero el laboratorio me permitió reforzarlos y aprender específicamente sobre la creación de repositorios remotos directamente desde la terminal, ya que anteriormente siempre había trabajado clonando repositorios existentes desde GitHub.

### 1. Inicializar un Repositorio Local
- **Descripción**: Se creó una carpeta dedicada para el laboratorio en la computadora. Luego, se abrió una terminal y se navegó a esa carpeta para inicializar un repositorio Git.
- **Comandos utilizados**:
  ```
  git init
  ```
- **Explicación**: `git init` inicializa un nuevo repositorio Git en el directorio actual, creando la carpeta oculta `.git` que contiene toda la información necesaria para el control de versiones.
- **Resultado**: Se obtuvo un repositorio Git vacío, listo para agregar archivos.

### 2. Agregar y Confirmar Cambios
- **Descripción**: Se creó un archivo `README.md` y se agregó contenido básico. Luego, se agregó el archivo al área de preparación y se realizó un commit.
- **Comandos utilizados**:
  ```
  git add README.md
  git commit -m "Primer commit: agregado README.md"
  ```
- **Explicación**: `git add README.md` agrega el archivo al área de preparación (staging area), preparándolo para el commit. `git commit -m "Primer commit: agregado README.md"` confirma los cambios en el repositorio con un mensaje descriptivo.
- **Resultado**: El archivo fue agregado y confirmado, creando el primer commit en el historial.

### 3. Explorar el Historial de Commits
- **Descripción**: Se revisó el historial de commits para ver los cambios realizados.
- **Comandos utilizados**:
  ```
  git log
  ```
- **Explicación**: `git log` muestra una lista de commits en orden cronológico inverso, incluyendo el hash del commit, autor, fecha y mensaje.
- **Resultado**: Se visualizó el commit realizado, mostrando detalles como el hash único y el mensaje "Primer commit: agregado README.md".

### 4. Trabajar con Branches
- **Descripción**: Se creó un nuevo branch llamado `develop`, se cambió a él, se realizaron cambios en `README.md`, se hizo un commit, y luego se fusionó de vuelta al branch principal (`main`).
- **Comandos utilizados**:
  ```
  git branch develop
  git checkout develop
  git add README.md
  git commit -m "Agregada descripción en develop"
  git checkout main
  git merge develop
  ```
- **Explicación**: `git branch develop` crea un nuevo branch. `git checkout develop` cambia al branch `develop`. Los comandos `git add` y `git commit` agregan cambios y confirman en el nuevo branch. `git checkout main` regresa al branch principal. `git merge develop` fusiona los cambios del branch `develop` en `main`.
- **Resultado**: Los cambios del branch `develop` se integraron exitosamente en `main`, manteniendo un historial limpio.

### 5. Trabajar con un Repositorio Remoto
- **Descripción**: Se creó un repositorio en GitHub y se conectó con el repositorio local para subir los cambios.
- **Comandos utilizados**:
  ```
  git remote add origin <URL_del_repositorio>
  git push -u origin main
  ```
- **Explicación**: `git remote add origin <URL_del_repositorio>` agrega el repositorio remoto como "origin". `git push -u origin main` sube los commits del branch `main` al repositorio remoto y establece el upstream para futuros pushes.
- **Resultado**: Los cambios locales se subieron a GitHub, sincronizando el repositorio local con el remoto.

*Nota*: Las capturas de pantalla de los comandos ejecutados y sus resultados se incluyen en los anexos.

## Conclusiones

Durante este laboratorio, reforcé mis conocimientos previos sobre Git, ya que ya tenía experiencia con comandos básicos como `init`, `add`, `commit`, `branch`, `checkout` y `merge`. Sin embargo, el aspecto más valioso que aprendí fue el manejo de repositorios remotos directamente desde la terminal, específicamente la creación y configuración de un repositorio en GitHub sin clonarlo previamente. Anteriormente, siempre había trabajado clonando repositorios existentes, por lo que este enfoque me permitió entender mejor el flujo completo de integración local-remota.

En cuanto a dificultades, no encontré obstáculos significativos gracias a mi experiencia previa, pero sí noté lo importante que es recordar la sintaxis exacta de comandos como `git push -u origin main`, que permiten vincular mi rama local con la remota de manera correcta. Esto lo resolví revisando la documentación de Git y practicando en el laboratorio. En general, la práctica me ayudó a consolidar buenas rutinas en el uso de control de versiones y me preparó mejor para colaborar en proyectos reales.


## Anexo

**Imagen 1:** Captura de pantalla mostrando los comandos Git ejecutados durante la inicialización del repositorio local, agregado de archivos, commits, exploración del historial y trabajo con branches.

![alt text](../Informe//Imagenes/image-1.png)

**Imagen 2:** Captura de pantalla mostrando los comandos Git para conectar y subir cambios a un repositorio remoto en GitHub.

![alt text](../Informe//Imagenes/image-2.png)