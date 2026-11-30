
# Práctica 1: Tu primer repositorio, de local a GitHub

**Materia:** Fundamentos de Ingeniería de Software  
**Unidad:** 4  
**Práctica:** 1  
**Tema:** Git y GitHub

## Introducción

En esta práctica se aprenderá a utilizar Git para administrar las versiones de un proyecto. Se creará un repositorio local, se realizarán modificaciones en archivos y se guardará el historial mediante commits. Finalmente, se conectará el repositorio local con GitHub.

## Desarrollo

### Paso 1. Crear la carpeta e iniciar el repositorio

Primero se creó una carpeta llamada `practica-git`, donde se almacenará el proyecto.

**Comandos utilizados:**

```bash
mkdir practica-git
cd practica-git
git init
```

**Descripción de los comandos:**

- `mkdir practica-git`: crea la carpeta del proyecto.
- `cd practica-git`: permite entrar a la carpeta.
- `git init`: inicializa un repositorio Git vacío.

**Resultado obtenido:**

Git inicializó correctamente el repositorio en la siguiente ubicación:

`/home/pc_entropy_404/practica-git/.git/`

**Evidencia:**

![Creación del repositorio](imagenes/01_creacion_repositorio.png)


### Paso 2. Revisar el estado del repositorio

Se ejecutó el comando `git status` para comprobar el estado actual del repositorio.

**Comando utilizado:**

```bash
git status
```

**Resultado obtenido:**

Git indicó que estamos trabajando en la rama `master` y que todavía no existen commits.

También identificó los archivos `Practica_1_Git_GitHub.md` y la carpeta `imagenes/` como elementos sin seguimiento.

Esto significa que Git todavía no los ha agregado al área de preparación (staging).

**Evidencia:**

![Estado inicial del repositorio](imagenes/02_estado_inicial.png)


### Paso 3. Crear el primer archivo

Se creó un archivo llamado `pendientes.md` utilizando el comando `echo`.

**Comandos utilizados:**

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
```

**Descripción:**

- `echo`: permite escribir texto.
- `>`: crea el archivo y coloca el contenido indicado.
- `git status`: permite comprobar el estado del repositorio.

**Resultado obtenido:**

Se creó correctamente el archivo `pendientes.md`, el cual apareció como archivo sin seguimiento (*Untracked files*). Esto significa que todavía no se ha agregado al área de preparación de Git.

**Evidencia:**

![Creación del archivo pendientes](imagenes/03_creacion_pendientes.png)


### Paso 4. Agregar el archivo al área de preparación (staging)

Se utilizó el comando `git add` para agregar el archivo `pendientes.md` al área de preparación de Git.

**Comandos utilizados:**

```bash
git add pendientes.md
git status
```

**Descripción:**

- `git add pendientes.md`: agrega el archivo al área de preparación.
- `git status`: permite comprobar que el archivo está listo para confirmarse.

**Resultado obtenido:**

El archivo `pendientes.md` apareció en verde bajo la sección de cambios a ser confirmados (*Changes to be committed*). Esto indica que está preparado para realizar el primer commit.

**Evidencia:**

![Archivo agregado al staging](imagenes/04_archivo_staging.png)



**Primer commit:**

Se ejecutó el comando `git commit` para guardar la primera versión del archivo `pendientes.md` en el historial del repositorio.

**Comando utilizado:**

```bash
git commit -m "Crea lista de pendientes"
```

**Resultado obtenido:**

El commit se realizó correctamente con el identificador `f302a66` y el mensaje `Crea lista de pendientes`. Git confirmó la creación del archivo con una línea de contenido.

**Evidencia:**

![Primer commit](imagenes/05_primer_commit.png)


### Paso 5. Realizar un segundo cambio

Se agregaron dos nuevas tareas al archivo `pendientes.md` utilizando el comando `echo`.

**Comandos utilizados:**

```bash
echo "- Aprender Git" >> pendientes.md
echo "- Crear mi cuenta de GitHub" >> pendientes.md
git diff
```

**Descripción:**

- `echo`: permite agregar texto al archivo.
- `>>`: agrega contenido al final del archivo sin eliminar el contenido anterior.
- `git diff`: muestra las diferencias entre la versión guardada y los cambios actuales.

**Resultado obtenido:**

Git mostró las dos nuevas tareas agregadas al archivo `pendientes.md`, identificándolas con el símbolo `+`.

**Evidencia:**

![Diferencias de Git](imagenes/06_diferencias_git_diff.png)

**Segundo commit:**

Después de agregar los cambios al área de preparación, se creó un segundo commit para guardar las modificaciones realizadas.

**Comandos utilizados:**

```bash
git add .
git commit -m "Agrega dos tareas a la lista"
```

**Resultado obtenido:**

El segundo commit se realizó correctamente con el identificador `f8c8467` y el mensaje `Agrega dos tareas a la lista`.

Git registró 8 archivos y 67 inserciones, incluyendo el documento de documentación y las imágenes de evidencia que se encontraban en la carpeta del proyecto.

**Evidencia:**

![Segundo commit](imagenes/07_segundo_commit.png)




### Paso 6. Crear el archivo README.md

Se creó un archivo llamado `README.md` con una breve descripción del proyecto.

**Comandos utilizados:**

```bash
echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
```

**Descripción:**

- `echo`: escribe el texto indicado dentro del archivo.
- `>`: crea el archivo o reemplaza su contenido.
- `git add README.md`: agrega el archivo al área de preparación.
- `git commit`: guarda el archivo en el historial del repositorio.

**Resultado obtenido:**

Se creó correctamente el archivo `README.md` y se registró mediante el tercer commit, con el identificador `88e7fbd` y el mensaje `Agrega README`.

**Evidencia:**

![Creación del README](imagenes/08_creacion_readme.png)




### Paso 7. Revisar el historial de commits

Se utilizó el comando `git log --oneline` para consultar el historial de versiones guardadas en el repositorio.

**Comando utilizado:**

```bash
git log --oneline
```

**Descripción:**

- `git log`: muestra el historial de commits.
- `--oneline`: presenta cada commit en una sola línea, mostrando su identificador y mensaje.

**Resultado obtenido:**

Se visualizaron correctamente los tres commits realizados durante la práctica:

1. `88e7fbd` - Agrega README.
2. `f8c8467` - Agrega dos tareas a la lista.
3. `f302a66` - Crea lista de pendientes.

Esto permite comprobar que Git conserva el historial de cambios del proyecto.

**Evidencia:**

![Historial de commits](imagenes/09_historial_commits.png)






### Paso 9. Conectar el repositorio local con GitHub

Se conectó el repositorio local con el repositorio remoto creado en GitHub mediante el comando `git remote add`.

**Comandos utilizados:**

```bash
git remote add origin https://github.com/entropy404Git/practica-git.git
git remote -v
```

**Descripción:**

- `git remote add origin`: establece una conexión con el repositorio remoto y le asigna el nombre `origin`.
- `git remote -v`: muestra las direcciones configuradas para descargar y subir cambios.

**Resultado obtenido:**

Git reconoció correctamente el repositorio remoto mediante la dirección de GitHub. Se comprobó que las direcciones de descarga (fetch) y subida (push) están configuradas.

**Evidencia:**

![Conexión del repositorio remoto](imagenes/10_conexion_repositorio_remoto.png)





**Subir el repositorio local a GitHub:**

Se utilizó el comando `git push` para enviar los commits y archivos del repositorio local al repositorio remoto de GitHub.

**Comandos utilizados:**

```bash
git branch -M master
git push -u origin master
```

**Descripción:**

- `git branch -M master`: establece el nombre de la rama como master.
- `git push -u origin master`: sube los cambios a GitHub y configura el seguimiento de la rama remota.

**Resultado obtenido:**

La transferencia se realizó correctamente. GitHub recibió los objetos del repositorio y creó la rama remota `master`, configurándola para realizar el seguimiento de `origin/master`.

**Evidencia:**

![Subida del proyecto a GitHub](imagenes/11_push_github.png)






### EXTRA. Crear el archivo .gitignore

Se utilizó el archivo `.gitignore` para indicar a Git qué archivos y carpetas debe ignorar durante el seguimiento del proyecto.

**Contenido del archivo:**

```gitignore
*.log
secretos/
```

**Descripción:**

- `*.log`: indica que Git debe ignorar los archivos con extensión `.log`.
- `secretos/`: indica que Git debe ignorar la carpeta llamada `secretos`.

**Resultado obtenido:**

Se configuró correctamente el archivo `.gitignore` con las dos reglas solicitadas.

**Evidencia:**

![Archivo gitignore](imagenes/13_creacion_gitignore.png)




**Comprobación de archivos ignorados:**

Se creó un archivo llamado `prueba.log` para comprobar que las reglas del archivo `.gitignore` funcionan correctamente.

**Comandos utilizados:**

```bash
touch prueba.log
git status
```

**Resultado obtenido:**

Al ejecutar `git status`, el archivo `prueba.log` no apareció entre los archivos sin seguimiento. Esto demuestra que Git está ignorando correctamente los archivos con extensión `.log`, de acuerdo con la configuración establecida en `.gitignore`.

**Evidencia:**

![Archivo log ignorado](imagenes/14_archivo_log_ignorado.png)




**Guardar y subir el archivo .gitignore:**

Después de comprobar que Git ignoraba correctamente los archivos `.log`, se agregó el archivo `.gitignore` al área de preparación, se creó un commit y se subieron los cambios a GitHub.

**Comandos utilizados:**

```bash
git add .gitignore
git commit -m "Agrega archivo gitignore"
git push
```

**Resultado obtenido:**

El commit se creó correctamente con el identificador `9c993fe` y el mensaje `Agrega archivo gitignore`. Posteriormente, los cambios se enviaron al repositorio remoto de GitHub sin errores.

**Evidencia:**

![Commit y push de gitignore](imagenes/15_commit_push_gitignore.png)
