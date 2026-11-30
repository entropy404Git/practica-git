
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

