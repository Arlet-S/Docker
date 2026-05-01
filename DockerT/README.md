# Docker – Embedded Systems & IoT 🚀

Este proyecto demuestra cómo utilizar **Docker** para crear un entorno de desarrollo aislado y portátil. En este caso, el contenedor compila un programa en **C++** que genera datos matemáticos y utiliza **Gnuplot** para producir una imagen del conjunto de Julia.

---

## 1. ¿Qué es Docker y por qué lo usamos?
Docker es una plataforma de "contenedorización" que permite empaquetar software con todas sus dependencias. 

*   **Aislamiento**: Evita conflictos entre versiones de programas en tu computadora.
*   **Portabilidad**: El contenedor funcionará igual en Windows, Linux o Mac.
*   **Eficiencia**: A diferencia de las máquinas virtuales, los contenedores comparten el núcleo del sistema, siendo mucho más ligeros y rápidos.

---

## 2. Pre-requisitos y Configuración

Para ejecutar este proyecto en Windows, es indispensable configurar el entorno de virtualización:

### A. Instalar WSL  (Windows Subsystem for Linux)
Docker Desktop en Windows requiere **WSL** para correr contenedores de Linux de forma nativa.
1. Abre **PowerShell** como administrador.
2. Ejecuta el comando: `wsl --install`.
3. Reinicia tu computadora cuando termine el proceso.

### B. Instalar Docker Desktop
1. Descarga el instalador desde [docker.com](https://www.docker.com/).
2. Durante la instalación, asegúrate de que la opción **"Use WSL 2 based engine"** esté marcada.
3. Abre Docker Desktop y asegúrate de que el icono de la ballena esté en verde (activo).

---

## 3. Estructura del Proyecto
Para que el contenedor funcione correctamente, los archivos deben estar organizados de la siguiente manera:

*   `Dockerfile`: Instrucciones para armar la imagen (SO, compiladores, Gnuplot).
*   `Makefile`: Automatización de la compilación y ejecución.
*   `src/`: Carpeta con el código fuente (`main.cpp`).
*   `scripts/`: Carpeta con el script de graficación (`julia_set.gp`).
*   `output/`: Carpeta donde se guardarán los resultados finales.

---
## 4. Guía de Uso: Paso a Paso

Sigue estos comandos en tu terminal (PowerShell) dentro de la carpeta del proyecto:

### Paso 1: Construir la Imagen
Este paso descarga Ubuntu e instala las herramientas necesarias.

```powershell
docker build -t ambiente_c_mas_mas .
```

### Paso 2: Ejecutar el Contenedor
Este comando compila el código, genera los datos y crea la imagen .png.
```powershell
run -ti --rm -v "${PWD}:/usr/src/app" ambiente_c_mas_mas
```
Explicación de banderas:

-ti: Modo interactivo para ver el progreso.

--rm: Borra el contenedor al terminar para no ocupar espacio innecesario.

-v: Crea un "puente" (volumen) entre tu carpeta de Windows y el contenedor.

### Paso 3: Limpiar Archivos Temporales (Opcional)

Si deseas borrar los archivos binarios y objetos generados para reiniciar el proceso:  
```powershell
run --rm -v "${PWD}:/usr/src/app" ambiente_c_mas_mas make clean
```
## 5. Resultados
Al finalizar con éxito, verás el mensaje "✅ Proceso Finalizado". Podrás encontrar los resultados en la carpeta /output:
julia_set.txt: Los datos brutos del fractal.
julia_set.png: La imagen visual del conjunto de Julia generada por Gnuplot.


Estudiante: Sanchez De Jesus Arlet

Materia: Embedded Systems & IoT