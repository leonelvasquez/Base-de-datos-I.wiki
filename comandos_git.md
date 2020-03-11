Comandos de Git:

clone: Clona un repositorio dentro de un nuevo directorio.

init: Crea un repositorio de Git vacío o reinicia el que ya existe.

add        
	Agrega contenido de carpetas al índice

mv         
	Mueve o cambia el nombre a archivos, directorios o enlaces simbólicos

reset      
	Reinicia el HEAD actual a un estado especifico

rm        
	Borra archivos del árbol de trabajo y del índice

bisect     
	Use la búsqueda binaria para encontrar el commit que introdujo el bug

grep       
	Imprime las líneas que concuerdan con el patron

log        
	Muestra los logs de los commits

show       
	Muestra varios tipos de objetos

status     
	Muestra el estado del árbol de trabajo

branch     
	Lista, crea, o borra ramas

checkout   
	Cambia ramas o restaura los archivos de tu árbol de trabajo

commit     
	Graba los cambios en tu repositorio

diff       
	Muestra los cambios entre commits, commit y árbol de trabajo, etc

merge  
	Junta dos o mas historiales de desarrollo juntos

rebase    
	Vuelve a aplicar commits en la punta de otra rama

tag        
	Crea, lista, borra o verifica un tag de objeto firmado con GPG


fetch    
	Descarga objetos y referencias de otro repositorio

pull      
	Realiza un fetch e integra con otro repositorio o rama local

push   
	 Actualiza referencias remotas junto con sus objetos asociados

git init

	Podemos ejecutar ese comando para crear localmente un repositorio con GIT y así utilizar todo 	el 
        funcionamiento que GIT ofrece. Basta con estar ubicados dentro de la carpeta donde tenemos 	nuestro 
        proyecto y ejecutar el comando. Cuando agreguemos archivos y un commit, se va a 	crear el branch 
         master por defecto.

git add + path
        Agrega al repositorio los archivos que indiquemos.

git add -A
         Agrega al repositorio TODOS los archivos y carpetas que estén en nuestro proyecto, los cuales GIT no 
         está siguiendo.

git commit -m "mensaje" + archivos
         Hace commit a los archivos que indiquemos, de esta manera quedan guardados nuestras modificaciones.

git commit -am "mensaje"
         Hace commit de los archivos que han sido modificados y GIT los está siguiendo.

git checkout -b NombreDeBranch
       Crea un nuevo branch y automaticamente GIT se cambia al branch creado, clonando el branch desde donde 
       ejecutamos el comando.

git branch
        Nos muestra una lista de los branches que existen en nuestro repositorio.

git checkout NombreDeBranch
        Sirve para moverse entre branches, en este caso vamos al branch que indicamos en el comando.

git merge NombreDeBranch
        Hace un merge entre dos branches, en este caso la dirección del merge sería entre el branch que 
        indiquemos en el comando, y el branch donde estémos ubicados.

git status
       Nos indica el estado del repositorio, por ejemplo cuales están modificados, cuales no están siendo 
       seguidos por GIT, entre otras características.

git clone URL/name.git NombreProyecto
        Clona un proyecto de git en la carpeta NombreProyecto.

