## Ficha tecnica ¿Cómo programar un repositorio remoto?  

- Un repositorio remoto en GitHub permite almacenar y compartir un proyecto en línea. 
Primero, crea un repositorio en GitHub y copia su URL. Luego, vincula tu proyecto local con 
`git remote add origin <URL>`. 
Finalmente, envía los archivos con `git push -u origin main` para sincronizarlos con GitHub por primera vez.

- Para enlazar y subir el código local a un repositorio remoto se utilizan varios comandos de Git. 
1. `git remote add origin <URL>` registra la dirección del repositorio remoto. 
2. `git branch -M main` define `main` como la rama principal. 
3. `git add .` prepara los archivos para el siguiente commit, 
4. `git commit -m "mensaje"` guarda los cambios en el historial local y 
5. `git push -u origin main` transfiere los commits al repositorio remoto, estableciendo 
el seguimiento entre la rama local y la remota.

# Los comandos mas importantes entre la nube y local

## git push: 
Envía los commits del repositorio local al repositorio remoto, sincronizando los cambios realizados en el equipo con la nube

## git pull:
Descarga los cambios más recientes del repositorio remoto y los integra automáticamente en la rama local, manteniendo el proyecto actualizado y sincronizado con las modificaciones realizadas por otros colaboradores.

![Uso correcto del comando push](./imagenes/Ev.5.png)
