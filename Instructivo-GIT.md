De forma de poder usar bien los comandos de git, dejo un instructivo que permita hacer las funcionalidades básicas

1) # **CREACIÓN DE REPOSITORIOS**.
  Los repositorios en github, pueden ser creados de cero, o ser una carpeta ya existente de forma remota.

    **A)** Si quiero que una carpeta remota sea un nuevo repositorio en git:
          i. Abro git bash
         ii. Me posiciono en la carpeta que quiero como raíz.
        iii. Ejecuto:
                git init                           (Crea la carpeta como raíz de un repositorio)
                git add .                          (Agrega se agrega todo lo que se tiene en la carpeta)
                git commit -m 'comentario ..'      (Guarda todo lo agregado en un commit)
                git add origin https...            (Se agrega este nuevo repositorio al URL propio de su cuenta de github)
                git push -u origin master          (Se sube el commit hecho, al repositorio recién creado)

   **B)** Si quiero clonar un repositorio existente en github:
          i. Del repositorio de la web, busco en 'clone or download' y copio la url
         ii. Abro git bash
        iii. Me posiciono en la carpeta donde quiero que se guarde el repositorio.
         iv. Ejecuto:
                git clone https ...              (Se debe pegar la URL recién copiada)
                cd nombreDelRepositorio          (Hace que entremos a la carpeta del repositorio)
                npm install ó yarn install         (Para instalar todas las dependencias del repositorio)

2) # **MANEJO DE BRANCHES**
   Un branch es una ramificación de código, que permite tener una copia entera del código del cual se está haciendo el branching. Esto sirve mucho para no hacer modificaciones directas en el código de la rama principal, sino que sólo se hace el cambio en la nueva ramificación. Tener en cuenta que la nueva rama, no va a tener copia entera de todo el proyecto, sino solo de la rama de la cual estoy sacando esta nueva rama.
  Todos los comandos siguientes, se van a ejecutar directamente desde git bash.

  **A)** Crear un nuevo branch:
        i. Me posiciono en el branch del cual quiero hacer una nueva ramificación.
       ii. Ejecuto:
             git branch NombreNuevoBranch         (Se crea la rama con el nombre especificado)
             git checkout NombreNuevoBranch       (Para cambiar mi posición a la nueva rama creada)
                        ó
             git checkout -b NombreNuevoBranch    (Crea la rama y se cambia a ella en un solo paso)

  **B)** Ver todos los branch existentes. Cambiarme de un branch a otro. Y eliminar un branch existente:
       i. Ver los branchs:
             git branch                             (Lista los branch, y de color distinto distingue el branch actual)
      ii. Cambiarme entre branchs:
             git checkout NombrePróximoBranch
     iii. Eliminar un branch:
             git branch -b NombreDelBranchAEliminar

  **C)** Borrar cambios hechos en un branch:
       i. Ver todos los cambios hechos en el branchs:
             git status                      (Lista los archivos modificados. Color verde ya agregados y rojo sin agregar)
     iii. Eliminar cambios:
             git checkout -- NombreDelArchivoAEliminar
               'Se debe ejecutar el comando anterior por cada modificación que quiera eliminar'

  **C)** Pasar todos los cambios hechos de un branch a otro:
       i. Me posiciono en el branch que tiene todos los cambios.
      ii. Me cambio al branch donde quiero que estén los cambios. Ejecuto:
           git checkout NombreDelOtroBranch

    Si en el otro branch, también existían cambios, va a dar error el comando anterior. Se debe volver al branch donde no quiero que queden los cambios y ejecutar:
          git stash                  
          git checkout BranchDondeQuieroLosCambios
          git stash pop
           'Si existiera algún conflicto, se debe abrir el código, donde van a esta presente el/los conflictos, y te das las opciones de solución en cada caso'

2) # **HACER PUSH A REPOSITORIO ORIGINAL**
   Esto hace que los cambios que hayamos hecho en nuestro branch, sean visibles y accesibles en el repositorio original de la web. Puede que se suban todos los cambios o elegir sólo aquellos cambios que quiero subir.
   Los siguientes comandos se ejecutarán desde git bash

  **A)** Subir todos los cambios hechos en un branch en específico 
       i. Posicionarme en el branch donde tengo los cambios hechos
      ii. Para ver todos los cambios que se hicieron en el branch, ejecuto:
           git status             
          En color rojo saldrán los cambios no guardados, y en verde los ya guardados. Además de diferenciar aquellos archivos agregados de los modificados.
     iii. Ejecuto:
           git add .                           (Se guardan todos los cambios hechos)
           git commit -m 'Algún comentario'    (Creo el commit con todos los cambios y un comentario)
           git push -u origin NombreDelBranch  (Se suben el/los commits hechos de un branch en específico)

  **B)** Subir _solo algunos de los cambios_ hechos en un branch en específico 
       i. Posicionarme en el branch donde tengo los cambios hechos
      ii. Para ver todos los cambios que se hicieron en el branch, ejecuto:
           git status             
          En color rojo saldrán los cambios no guardados, y en verde los ya guardados. Además de diferenciar aquellos archivos agregados de los modificados.
     iii. Ejecuto:
           git add  NombreDelArchivo           (Se agregará solo el archivo especificado)
            'ejecutar el comando anterior tantas veces, como archivos quiera agregar'
           git commit -m 'Algún comentario'    (Creo el commit con todos los cambios y un comentario)
           git push -u origin NombreDelBranch  (Se suben el/los commits hechos de un branch en específico)






                
                   
    