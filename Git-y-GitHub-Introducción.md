## Tema Git y GitHub

### Claves SSH --> aumentan la seguridad de comunicación con GitHub [Buenas Prácticas]

### Términos en común: 
- Staging[cuando le damos (git add .) los archivos quedan en staging]
- Detached Head[cuando estamos en el hash de un commit que no es el HEAD]
___
---
### **Branch --> se pueden crear tantas ramas como sea necesario, para apoyar tareas o incluso para recuperar commits anteriores, Git maneja los commits las ramas solo son un medio o  herramienta para tal fin.**
***
### RAMAS SAGRADAS: Main o Master, deberíamos bloquear esta rama para que no se pueda editar salvo que sea por medio de un Pull Request[viene siendo lo mismo que un merge pero un Pull Request necesita del permiso de alguien más, es este caso el equipo de trabajo, Pull Request también brinda la oportunidad de Revisar el codigo], la rama Main es muy importante porque en esta esta nuestro proyecto en su versión más mejor, si existe algún error en esta rama las buenas prácticas dictan que debe solucionarse lo antes posible por medio de una branch auxiliar llamada HotFix, no se debe modificar           sobre la rama main. Al final la rama que se va a nuestro servidor de producción es Main 
***	
### RAMAS IMPORTANTES: Development, esta rama es donde se unen todas las soluciones a los requerimientos necesarios de nuestro proyecto, Frontend, Backend y demás que surjan, esta rama ira a nuestro servidor de desarrollo, aquí es donde hacen pruebas, ajustes entre otros. existe documentación en la que hablan de una rama Release, que cubriría el papel de ir al servidor de desarrollo, en este caso development pasaría a ser solo la rama en la que se unen todos los componentes del proyecto 
***	
### RAMAS AUXILIARES[Features]: una rama auxiliar puede categorizarse dentro de Development, son ramas que atacan problemáticas en particular, como Frontend, Backend y demás necesarias estas actúan en pro de Development, así mismo, pueden tener sus propias ramas auxiliares de ser necesario.	
---
___
Acciones --> podemos utilizar una cantidad de comandos interesantes;

- importante siempre hacer pull antes que push y antes que hacer pull hagamos commit sobre nuestros archivos para que no se vean afectados por la nueva información entrante, trackear nuestra información por medio de commits nos ahorrara muchos inconvenientes.
	
- hacer pasar archivos selectivamente[git checkout <source_branch> <paht_archivos_que_quiero_pasar>]: debo estar parado sobre la rama a la que quiero enviar los archivos, muy útil en el caso 	de que en una rama en la que yo este atacando un problema por ejemplo se generen varias soluciones, pero yo solo quiero enviar una solución a Development, la que según mi criterio mejor lo soluciona, en este caso no quiero hacer un merge total enviando 	todos mis archivos, sino que solo estoy interesado en enviar esa solución en particular.
	
- traerme un commit de otra rama[git cherry-pick <hash_commit>]: como habíamos hablado 	anteriormente Git gira entorno a los commit y yo puedo traerme un commit de otra branch a mi HEADER en mi rama actual, en este caso tengo que estar en la rama donde quiero traer el commit y ejecutar el comando

- volver en el tiempo a un commit anterior [git checkout <hash_commit>]: si necesitamos 	información o código de un commit anterior, si nos equivocamos, borramos algo o pasa cualquier cosa, no pasa nada!! siempre y cuando este trackeado en un commit puede recuperarse!! 

- Restaurar información de un commit antiguo [git branch <branch_auxiliar>]: en este caso cuando estamos en un Detached Head y queremos recuperar cierta información solo tenemos que crear una rama, Git automáticamente cuando crea una rama, copia la rama en la que estamos, como estamos en un detached head va a crear una rama cuyo HEAD es el commit antiguo, luego de esto tenemos que irnos al branch donde queremos restaurar esta información y hacer un merge para que esta información o código quede como HEAD en esta rama, incluso podemos hacer commits sobre un Detached Head!!

- Crear alias [alias < apodo >="< comando >"]: podemos asignarle una palabra corta a un comando que parezca muy largo y complicado para no tener que escribirlo cada vez que lo vayamos a utilizar, esto solo funciona en el repositorio local de cada uno de nosotros.

- Crear Tags [git tag -a <#Vesion> -m"< mensaje >" <hash_del_commit>]: los tags son banderas que podemos colocar en nuestro proyecto para decir, ey en este commit paso algo interesante, normalmente se usa para crear las versiones de un aplicativo, por medio de estos tags podemos viajar entre versiones si así fuese necesario.

- Hacer Pull Request: no solamente Git nos ofrece herramientas para manejar nuestro proyecto, también GitHub, en este caso Pull Request nos permite hacer merge a main, de una manera segura, como ya sabemos main no debería ser editado de una manera fácil, y los merge que ocurran deberían estar revisados y aprobados por mínimo otro miembro del equipo de esta manera nuestro proyecto se mantendrá en la mejor condición posible, y siempre tendremos una aplicación funcional.
---
---
### Recomendaciones --> sin miedo al éxito, no tengamos miedo de experimentar con Git, siempre y cuando trackemos la información y código por medio de commits no hay problema, de modificar archivos, implementar nuevas soluciones, o incluso descartarlas. **Es también muy buena práctica que por cada tarea que se desarrolle asignarle el hash del commit en la que se desarrolló, de esta manera sabemos que commit realizó la implementación de una tarea** y en caso de ser necesario se puede volver a ese commit  y acceder a los cambios realizados en el mismo, esto puede realizarse por medio de Trello o incluso GitHub.

