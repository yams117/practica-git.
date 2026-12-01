# Práctica 2: Ramas y Pull Request
Alumno: yamiel meza galindo
Docente: Diego alberto paredes bollas 

30/11/26

---
# INTRODUCCION 

---

# Paso 1. Asegurarte de estar actualizado

lo que hacemos con este comando es cambiar de rama a la de master pero ya estamos adentro
![img1](image-28.png)
 con git pull descargamos cambias de github
![img2](image-29.png)

---

# Paso 2. Crear una rama nueva
con este comando estamos creando y entrar a una nueva rama llamada agrega-seccion-metas
![img3](image-30.png)

para ver que rama estamos usando o mostrar las ramas usamos el siguiente comando
![img4](image-31.png)


---

# Paso 3. Hacer cambios en la rama

en la nueva rama vamos a hacer cambios 
![img5](image-32.png)
 y veremos el status pero no preparamos y no usamos commit
 ![img6](image-33.png)
despues vamos a ver cambios desde el ultimo commit 
![img7](image-34.png)
preparamos el archivo README.md 
![img8](image-35.png)
y hacemos commit
![img9](image-36.png)


--- 

# Paso 4. Comprobar que master no cambió

despues vamos a cambiar de rama 
![img10](image-37.png)
mostramos que hay en el archivo README.md pero cuando cambiamos de rama y solo muetra un comentario pero no los que acabamos de hacer por que esos estan en la otra rama 
![alt text](image-38.png)
cambiamos nuevamente de rama y mostramos el contenido aqui nos mostrara los comentarios que se havian hecho en esta rama 
![img12](image-39.png)

---

# Paso 5. Subir la rama a GitHub
aqui estamos subiendo los commit hechos al repositorio de githup
![img13](image-40.png)

---

# Paso 6. Abrir el Pull Request
aqui ya no le tome captura pero despues de recargar me salia una opcion en amarillo que decia "Compare & pull request" y ente ahi 

despues nos mando a esta ventana donde nosotros le vamosa darclik en crear pull
![alt text](image-23.png)
y adentro nos mostrara estas tres lineas que son las que agregamos
![img15](image-24.png)

---

# Paso 7. Fusionar (Merge)
vamosa dar clic en  en Merge pull request y luego a Confirm merge.
![img16](image-25.png)
aqui damos clic en confirm marge 
![alt text](image-26.png)
aqui yo tome la decicion de borrar la rama
![img18](image-27.png)

---

# Paso 8. Actualizar tu copia local
nuevamente cambiamos de rama
![img19](image-41.png)

descargamos los cambio
![img20](image-42.png)

despues vemos el istorial de commits 
![img21](image-43.png)

lo que deveriamos de ver esel commit de las metas ya dentro de master, y la rama local eliminada.
![img22](image-44.png)

---

# Paso 9. Practicar cómo deshacer errores
agregamos texto al archivo 
![img23](image-45.png)

veremos el status pero como no preparamos y no usamos commit nos aparecera en rojo 
![img24](image-46.png)
yo hice la primera opcipn que es esta
 Opción A: descartar el cambio (aún sin commit)
![img25](image-47.png)
vemos el estatus y nos sale esto, esto qyuiere decir que 
No hay cambios pendientes por guardar
![alt text](image-48.png)

---

# conclucion 
pudimos hacer una practica correctamente y hacer el cambio de ramas y que se vieran reflejados en github

---

# palabras clave 

Comandos: 	
git switch	  cambiar de rama
git branch	  crear o ver ramas
git push	  subir cambios a GitHub
git pull	  descargar cambios de GitHub
git merge	  unir ramas
git restore	  deshacer cambios no confirmados
git revert	  deshacer un commit ya guardado
git log       muestra los commit del repositorio