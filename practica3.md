# Práctica 3: Conflictos de fusión, stash y colaboración
Alumno: yamiel meza galindo
Docente: Diego alberto paredes bollas 

10/12/26

---
# INTRODUCCION

aprender a usar nuevos comandos y su funcionamiento 

---

# Parte A. Guardar cambios a medias con stash

primero entramos a la carpeta y despues entramos a la rama 
![img](image-49.png)

con git pull vamos a para descargar y combinar los cambios de un repositorio remoto 
![img](image-50.png)

vemos el status
![img](image-51.png)

---

# Paso 2. Empezar un cambio sin terminarlo

creamos un comentario y vemos el status pero aun o hemos hecho el add ni commit 
![img](image-52.png)

---

# Paso 3. Guardar el trabajo en el stash

usamos git stash sirve para guardar temporalmente cambios que aún no has confirmado (commit)
 ![img](image-53.png)

 vemos el status 
 ![img](image-54.png)
 Deberías ver el árbol de trabajo limpio otra vez esto quiere decir que tu cambio quedó guardado en un cajón tempora

vemos con un git stash list y nos tiene que parecer con el nombre que guardamos temporal mente 
![img](image-55.png)

---

# Paso 4. Atender la urgencia

creamos una nueva rama  y guardamos texto en el archivo README.md
![img](image-56.png)

creaqmos nuestro primer commit
![img](image-57.png)
 vamos a cambiar de rama y unirlas 
 ![img](image-58.png)

 ---

 # Paso 5. Recuperar tu borrador
lo que hace este git stash pop es 

- Tomar los cambios que estaban guardados en el stash.
- Volver a colocarlos en tu archivo pendientes.md.
- Eliminar el stash porque se aplicó correctamente.
 ![img](image-59.png)

 vemos el status para ver el estado del repositorio
  ![img](image-60.png)

  vemos lo que tiene adenrtro de esa carpeta y se puede ver lo que habiamos inplementado
  ![img](image-61.png)

  despues vamos a hacer commit para guardar y subiremos todo al repositorio

  ![img](image-62.png)

#  Punto de control A

git stash list no muestra nada.
git log --oneline incluye "Agrega autor al README" y "Agrega tarea pendiente".

![img](image-63.png)

---

# Parte B. Provocar y resolver un conflicto de fusión

Escenario: dos ramas modifican la misma línea del mismo archivo. Git no sabe cuál conservar y te pide decidir.

## Paso 1. Crear dos ramas que parten del mismo punto

creamos una nueva rama 
![img](image-64.png)

vamos a editar la primera linea de pendientes
![img](image-65.png)
este comando es para Crear una copia .bak.
Si todo sale bien, borra esa copia .bak.

despues preparamos y hacemos commit
![img](image-66.png)

ahora la otra rama desde manster:

![img](image-67.png)

---

# Paso 2. Fusionar la primera rama (sin problema)

 lo que acabamos de hacer es decir trae los cambios de la rama version-a y únelos a la rama master
![img](image-68.png)

---

# Paso 3. Fusionar la segunda rama (aquí aparece el conflicto)

merge sirve para combinar los cambios de una rama dentro de la rama en la que te encuentras actualmente

![img](image-69.png)

---

# Paso 4. Entender las marcas del conflicto

aplicamos un status para ver lo que pasa

![img](image-70.png)

vemos lo que muestra el archivo pero ya se convinaron las ramos recordemos
![img](image-71.png)

# Paso 5. Resolver el conflicto

usanos nano pendientes.md par ver el contenido 
![img](image-72.png)

borramos todo menos vercion A
esto quiere decir que el conflicto aun no esta resuelto
![img](image-73.png)

---

# Paso 6. Finalizar la fusión

preparamos pendientes.md para hacer commit 
![img](image-74.png)

despues usamos este comando donde: 
git log, muestra el histrial de commits
--oneline, muestra cada commit en una sola linea
--graph, dibuja un grafico con caracteres 

![img](image-75.png)

esto es para ver como se crearon y fusionaron las ramas

despues vamos a limpiar las ramas y este es el resultado
 
 ![img](image-76.png)

 ## Punto de control B
 
 - primer punto con git status
 ![img](image-77.png)
- no quedaron marcas
![img](image-78.png)
- tercer pundo donde se ve el historial de commits
![img](image-79.png) 

---

# Parte C. Simular colaboración: dos copias del mismo repositorio

# Paso 1. Clonar una segunda copia

primero nos salimos 
![img](image-81.png)
despues clonamos 
![img](image-80.png)

y despues entramos a la nueva copia
![img](image-82.png)

---

# Paso 2. La "compañera" hace un cambio y lo sube

agragamos un comentario y preparamos para hacer commit 
![img](image-83.png)
y subimos lo que se hico al repositorio

![img](image-84.png)

---

# Paso 3. Tú todavía no tienes ese cambio

vamoa ingresar a nuestra copia original
con el segundo commit vamos aver los ultimos 3 commits, pero no el commit de "agregar documentacion" no aparece aún.
![img](image-85.png)

---

# Paso 4. Ver qué hay en el remoto antes de traerlo

el primer comando sirve para descarga los cambios nuevos que existen

// fetch descarga la información pero no modifica tus archivos

y el segundo nos va amostrar los comits que estan en origin/master
![img](image-86.png)

---

# Paso 5. Traer los cambios

git pull sirve para descargar y unir automáticamente los cambios que están en el repositorio remoto

y despues vamosa ver el contenido  de pendientes.md y donde se ve el  comentario 
![img](image-87.png)

# Paso 6. Un push rechazado (muy común)

Ahora tú haces un cambio sin hacer pull antes, mientras la compañera sube otro

entramos a otra carpeta y le ponemos un comentario 
![img](image-88.png)
y el tercer comando hace 3 cosas uno prepara otro hace commit y el otro sube al repositorio

// En practica-git (tu copia, sin haber hecho pull):
aqui entramos al otro archivo agregamos datos
![img](image-89.png)

y usamos push para subir al repositorio pero recordemos que estamos en otro archivo y nos aldra un error 

![img](image-90.png)

este error es normal ya que Git te protege de pisar el trabajo de otra persona

solucion
![img](image-91.png)

cuando entre a ver con nano pendientes.md y borre todo menos la primera linea y despues guardamos 
![img](image-93.png)
![img](image-92.png)

---

# punto de control C 

primer punto dende se ve que se guardo 
![alt text](image-94.png)
 segundo punto esta imagen la recivle pero se ve las de ambos 
 ![alt text](image-95.png)

 ---

 # Parte D. Fork + Pull Request (contribuir a un proyecto ajeno)

 Escenario: quieres proponer un cambio a un proyecto que no es tuyo. No tienes permiso de escritura, así que haces un fork (tu propia copia en GitHub).

 # Paso 1. Hacer el fork

vamosa darle en create new fork
![img](image-96.png)

y despues nos vamos a salir y vamosa clonar 
![img](image-97.png)
![img](image-98.png)

y vamosa entrar a ella 
![img](image-99.png)

# Paso 3. Conectar el repositorio original como upstream

 al hacer esta coneccion deveriamos de ver origin (tu fork) y upstream (el original)
![alt text](image-100.png)

---

# Paso 4. Crear una rama y hacer tu aporte

aqui creamos una rama depuses un comentario y preparamos apara hacer commit 
![img](image-101.png)

---

# Paso 5. Abrir el Pull Request
aqui ya hice todos los paso
En este repositorio de práctica el PR normalmente no se fusiona, pero el proceso es idéntico al de un proyecto real
![img](image-102.png)

---

# Paso 6. Mantener tu fork actualizado

## Punto de control D

- Tu fork aparece en tu perfil de GitHub.
![img](image-103.png)
- git remote -v muestra origin y upstream.
![img](image-104.png)
- Tu Pull Request aparece en la pestaña Pull requests del repositorio original.
![img](image-105.png)

# Parte E. Etiquetas (tags) para marcar versiones

![img](image-106.png)

git tag -a v1.0 -m "Primera versión estable"

Crea una etiqueta (tag) llamada v1.0.
Añade la descripción: "Primera versión estable".

git tag, muestra todas las etiquetas existentes en el repositorio.

v1.0, es la etiqueta que acabas de crear.

git push origin v1.0, sube la etiqueta v1.0 al repositorio remoto (GitHub).

# Final

- Crear una rama final y editar tres archivos con un commit cada uno
Shell
![img](image-107.png)

- Provocar un conflicto y resolverlo

vamosa crear ramas de conflicto
![img](image-109.png)
mofificar
![img](image-110.png)
volver a final
![alt text](image-111.png)
vamos a modificar el mismo archivo
![alt text](image-112.png)
intentamos el marge
![alt text](image-113.png)
abrimos nano 
![alt text](image-114.png)
y borrarmos los lineas 
![img](image-108.png)
y resolvemos
![alt text](image-115.png)

- Usar git stash para atender un cambio urgente

![alt text](image-116.png)

-  Abrir un Pull Request y fusionarlo
![alt text](image-118.png)
- Etiquetar como v1.1 y subir a GitHub

![alt text](image-117.png)

---

# conclucion 
pudimos hacer los errors con exito, juntar 2 ramas resolver el conflicto 

---

# palabras clabe 
git switch, cambia de rama.

git switch -c, crea y cambia a una rama.



git merge, fusiona una rama con otra.

git stash, guarda cambios temporalmente.

git stash pop, ecupera los cambios guardados.

git pull, descarga y combina cambios.

git remote -v, muestra los repositorios remotos.

git remote add, agrega un repositorio remoto.

git remote remove, elimina un repositorio remoto.

git status, muestra el estado del repositorio.

git log, muestra el historial de commits.

git log --oneline, muestra commits resumidos.

git log --oneline --graph, muestra el historial con ramas y merges.

git branch, lista las ramas.

git clone, copia un repositorio remoto.

git tag, muestra etiquetas.

git tag -a,  Crea una etiqueta con descripción.

git push origin v1.0, sube una etiqueta a GitHub.

git push origin v1.1
Sube la etiqueta v1.1 a GitHub.