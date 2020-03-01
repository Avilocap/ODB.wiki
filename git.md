**PRÁCTICAS**
* [Uso de git](https://1984.lsi.us.es/wiki-egc/index.php/Uso_de_git)

**Cómo usar GIT según el tocapelotas del Rubito**

- Cuando quiero subir un cambio:
Actualizar el repositorio (mete la rama origin/master en tu master):

    ```git pull --rebase```


    ```git remote -v ```


 

- Creo una rama en la que voy a realizar los cambios (nunca cambio ningún fichero en la rama master).

    ```git branch NOMBRE_RAMA ```

- Después me cambio a esa rama:

    ```git checkout NOMBRE_RAMA ```

- Hago todos los cambios necesarios:
1. Si tengo que añadir un archivo: git add RUTA_ARCHIVO
2. Si tengo que hacer un commit (si un cambio lógico lleva más de un archivo, se separan por espacios los nombres de los archivos): git commit RUTA_ARCHIVO

- Subo la rama al servidor:

    ```git push origin NOMBRE_RAMA_REMOTA ```

- Cuando el cambio ya ha sido revisado y todo está correcto, nos situamos en la rama master:

    ```git checkout master ```

- Hacemos el merge de la rama local del cambio con la rama local master:

    ```git merge NOMBRE_RAMA master --no-ff ```

- Subimos la rama local master a la rama origin/master:

    ```git push origin master ```

- Cuando tengo que revisar el cambio de un compañero

- Nos bajamos la rama remota que ha subido el compañero (desde la rama master). Con esto se te crea una rama en 
local:

    ```git pull origin ```

    ```git checkout NOMBRE_RAMA_COMPAÑERO ```


- Ejecutar las pruebas, ver el checklist, ver la app con el cambio funcionando…

- Cuando tenemos que subir los cambios de DECIDE_EUROPA_CABINA a DECIDE_EUROPA

- Nos situamos en la rama del cambio que queremos subir (Una vez está subida a Decide-Europa-Cabina y está probada):

    ```git checkout NOMBRE_RAMA ```

- Borras en esa rama los archivos que darían conflicto, estos son: settings.py, travis.yml

- Intentas traerte a tu rama los cambios de Decide-Europa, para evitar conflictos en el propio
repositorio de Decide-Europa:

    ```git checkout remotes/upstream/master – RUTA_SETTINGS.PY RUTA_TRAVIS.YML ```

- Haces el commit de estos dos archivos:

    ```git commit RUTA_SETTINGS RUTA_TRAVIS ```

- Subes la rama que acabas de actualizar (con los cambios de DECIDE_EUROPA) a DECIDE_EUROPA_CABINA: 

    ```git push origin NOMBRE_RAMA_REMOTA ```

- Desde github, desde la vista de las ramas, haces un pull request de la RAMA_REMOTA que
quieres a la rama master de DECIDE_EUROPA.

- Cuando tenemos que traernos los cambios de DECIDE_EUROPA a DECIDE_EUROPA_CABINA
Estando en la rama master. Enlazamos el repositorio DECIDE_EUROPA con nuestro repositorio
local (se hace solo una vez):

    ```git remote add upstream git@github.com:decide-europa/decide-europa.git ```


- Traemos los cambios de la rama upstream/master a nuestra rama local master

    ```git pull upstream master --rebase```

- Subimos los cambios de nuestra rama local master a la rama master de
DECIDE_EUROPA_CABINA:

    ```git push ```

- Ver cambios realizados:

    ```git annotate <nombre del archivo>```

- Ver el contenido de un commit:

    ```git show <id_commit>```

- Descartar todos los cambios de un archivo:

    ```git checkout <nombre del archivo>```

# Git section

* Quitar un archivo que no queremos en el repo y el .gitignore no lo pilla: `sudo find . -name 'settings.json' -print0 | xargs -0 git rm -f --ignore-unmatch`

- SETUP: _Configuring user information used across all local repositories_.
   
    ```git config --global user.name “[firstname lastname]”```
    set a name that is identifiable for credit when review version history
    
    ```git config --global user.email “[valid-email]”```
    set an email address that will be associated with each history marker
   
    ```git config --global color.ui auto```
    set automatic command line coloring for Git for easy reviewing


- SETUP & INIT: _Configuring user information, initializing and cloning repositories_.

    ```git init```
    initialize an existing directory as a Git repository

    ```git clone [url]```
    retrieve an entire repository from a hosted location via URL


- STAGE & SNAPSHOT: _Working with snapshots and the Git staging area_.

    ```git status```
    show modified files in working directory, staged for your next commit

   ``` git add [file]```
    add a file as it looks now to your next commit (stage)

    ```git reset [file]```
    unstage a file while retaining the changes in working directory

    ```git diff```
    diff of what is changed but not staged

    ```git diff --staged```
    diff of what is staged but not yet committed

    ```git commit -m “[descriptive message]”```
    commit your staged content as a new commit snapshot


- BRANCH & MERGE: _Isolating work in branches, changing context, and integrating changes_.

    ```git branch```
    list your branches. a * will appear next to the currently active branch

    ```git branch [branch-name]```
    create a new branch at the current commit

    ```git checkout```
    switch to another branch and check it out into your working directory

    ```git merge [branch]```
    merge the specified branch’s history into the current one

    ```git log```
    show all commits in the current branch’s history


- INSPECT & COMPARE: _Examining logs, diffs and object information_.

    ```git log```
    show the commit history for the currently active branch

    ```git log branchB..branchA```
    show the commits on branchA that are not on branchB

    ```git log --follow [file]```
    show the commits that changed file, even across renames

    ```git diff branchB...branchA```
    show the diff of what is in branchA that is not in branchB

    ```git show [SHA]```
    show any object in Git in human-readable format


- SHARE & UPDATE: _Retrieving updates from another repository and updating local repos_.

   ```git remote add [alias] [url]```
    add a git URL as an alias

    ```git fetch [alias]```
    fetch down all the branches from that Git remote

    ```git merge [alias]/[branch]```
    merge a remote branch into your current branch to bring it up to date

   ```git push [alias] [branch]```
    Transmit local branch commits to the remote repository branch

    ```git pull```
    fetch and merge any commits from the tracking remote branch


- TRACKING PATH CHANGES: _Versioning file removes and path changes_.

    ```git rm [file]```
    delete the file from project and stage the removal for commit

    ```git mv [existing-path] [new-path]```
    change an existing file path and stage the move

    ```git log --stat -M```
    show all commit logs with indication of any paths that moved



- REWRITE HISTORY: _Rewriting branches, updating commits and clearing history_.

    ```git rebase [branch]```
    apply any commits of current branch ahead of specified one
    
    ```git reset --hard [commit]```
    clear staging area, rewrite working tree from specified commit



- TEMPORARY COMMITS: _Temporarily store modified, tracked files in order to change branches_.

    ```git stash```
    Save modified and staged changes

   ```git stash list```
    list stack-order of stashed file changes

    ```git stash pop```
    write working from top of stash stack

    ```git stash drop```
    discard the changes from top of stash stack

- WORKING WITH PARENT: _Pull changes from parent repository_.

`git remote add upstream git@github.com:decide-europa/decide-europa.git`
Add parent remote to your repository

`git pull upstream master`
Checkout changes from parent

`git push`
Include changes in your repository

- IGNORING PATTERNS: _Preventing unintentional staging or commiting of files_.

    ```
    logs/
    *.notes
    pattern*/
    ```
    Save a file with desired patterns as .gitignore with either direct string matches or wildcard globs.
    ```git config --global core.excludesfile [file]```
    system wide ignore pattern for all local repositories