# Práctica 1: Tu primer repositorio, de local a GitHub
Alumno: yamiel meza galindo
Docente: Diego alberto paredes bollas 

30/11/26

---

# Introduccion

aprender a cargar y guardar en ese momento con commits y el uso de nuevos comandos 

---

# Paso 1. Crear la carpeta e iniciar el repositorio
aqui fue la crecion de la carpeta y iniciamos en ella 

![img1](image.png)

---

# Paso 2. Revisar el estado
cuando dice branch master quiere decir que estamos trabajando con la rama de master 
abajo dice no commit eso quiere decir que aun no se ha aguardado ningun archivo
![img2](image-1.png)

---

# Paso 3. Crear tu primer archivo
se creo un primer archivo 
![img 3](image-2.png)

vemos el status  con esto podemos ver En qué rama estás,
que archivos han cambiado
que archivos están listos para un commit
que archivos aún no están siendo seguidos por Git
![img4](image-3.png)

---

# Paso 4. Agregarlo al staging y hacer el primer commit
git add quiere decir que prepare el archivo .md para despues ejecutar un commit 
![img5](image-4.png)

vemos el status y ya nos aparecera en verde 
![img6](image-5.png)

despues vamos a guardar con un commit lo que hace es guardar en ese momento y ponerle el nombre de "crea mi lista de pendientes"
![img7](image-6.png)
---

# Paso 5. Hacer un segundo cambio

agregamos informacion a ese archivo 
![img8](image-7.png)
 y vemos los cambios con git diff esto para ver los cambios desde el ultimo commit
 ![img9](image-8.png)
 
 con git add . quiere decir que va a preparar todo lo que hay aqui
 ![img10](image-9.png)
 y despues guardalo en "agregar dos tareas a la listas"
 ![img11](image-10.png)

---

# Paso 6. Un tercer commit con un archivo nuevo

aqui vamosa acrear un nuevo commit, creando un texto en un nuevo archivo 
![img12](image-11.png)
aqui vamosa preparar el archivo 
![img13](image-12.png)
y despues vamos a guardar con un commit y donde se guardo se llama README.md
![img14](image-13.png)


---

# Paso 7. Revisar el historial
con este comando nos sirve para ver el historial de commits de forma resumida.
![img15](image-14.png)

---

# Paso 8. Crear el repositorio en GitHub

ya conectamos nuestros repositosrio de github 
aqui ya no le tome captura pero ya esta hecha la conexion
![img16](image-15.png)
con este orden de comandos para hacer la conecion 


---

# Paso 9. Conectar y subir

con este orden de comandos para hacer la conecion 

- (el link que nos da hit cuando creamos el repositorio)
- git remote -v
- git branch -M master
- git push -u origin master

---

# Extra

## 1 Crea un archivo .gitignore que ignore los archivos *.log y la carpeta secretos/.
aqui se creo los archivos con texto 
![img17](image-16.png)

para verificar su contenido mostramos con cat
![img18](image-17.png)

## 2 Crea un archivo prueba.log y verifica con git status que Git no lo muestra
 creamos un archivo  llamado prueba.log
![img19](image-18.png)
 y con git status se ve que git no lo muestra esto por que no se ha aguardado nada y no se preparo

## Luego haz commit y push del .gitignore

aqui ya vamos a hacer commit pero primero preparamos el archivo
![img20](image-19.png)

aqui ya hacemos commit 
![img21](image-20.png)

aqui vamosa subir o cargar todo al repositorio de github
![img22](image-21.png)

despues vamos a ver los commits y se tiene que ver 
para ver los commitas realizados es con 
git log --oneline
![img23](image-22.png)

---
 # CONCLUCION

 aprendimos a usar nuevos comandos y a aprender a cargar archivos para despues guardarlos y cargarlos al repositorio de gitHub

 ---

 # palabras clave 

git status : Muestra el estado del repositorio.
git add : Prepara archivos para el próximo commit.
git commit : Guarda los cambios preparados.
git commit -m "mensaje" : Guarda los cambios con un mensaje.
git diff : Muestra los cambios realizados.
git log : Muestra el historial de commits.
git remote -v : Muestra los repositorios remotos.
git branch -M master : Renombra la rama actual a master.
git push -u origin master : Sube los commits y vincula la rama local con la remota.
git push : Sube los commits al repositorio remoto.