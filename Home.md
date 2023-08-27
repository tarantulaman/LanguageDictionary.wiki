- [Important](#Important)
- [Commands used](#Commands-used)
- [Commands to create icon in MacOS](#Commands-to-create-icon-in-MacOS)

---

#### Important

1. To build this project we must have Python 3.8 installed.

2. We must have installed "pip 3" of "python 3", according to the operating system where we are. 

3. We must have installed "pipenv" of "python 3", according to the operating system where we are. 
   
4. This project is created with the ORM SQAlchemy

6. To start our project we execute the commands in section **[Commands used](#Commands-used)**

---

#### Commands used

1. Los siguientes comandos los vamos a ejecutar dentro de la carpeta de
   nuestro proyecto

2. Creamos y activamos nuestro entorno de **pipenv**, dentro del directorio
   de nuestro proyecto mediante el siguiente comando

```
pipenv shell
```
* *Si se ha activado pipenv, debera mostrarnos de la siguiente
   manera la ruta de nuestro proyecto y se creara un archivo
  llamado **Pipfile***

```
(nombre_del_proyecto) $
```

* *Tambien si nos salimos de nuestro entorno virtual podemos 
   volver a activarlo con el comando anterior*


3. Instalamos el modulo SQAlchemy

```
pipenv install sqlalchemy
```

4. Instalamos el modulo de py2app

```
pipenv install py2app
```

5. Iniciamos nuestra aplicacion

```
python src/app.py
```

#### Commands to create icon in MacOS

1. Creamos el ejcutable para contruir nuestra aplicacion con "py2applet"

```
py2applet --make-setup LanguageDictionary.py resources/language-dictionary.icns
```

2. Construimos nuestra aplicacion, para que cree nuestro archivo .app

```
python setup.py py2app
```

3. Copiamos el contenido del codigo faltante siguiendo los siguientes pasos

```
a. Entramos a la carpeta "dist"
b. En la aplicacion creada damos clic en "Mostrar el contenido del paquete"
c. Copiamos la carpeta "src", en dentro de "/Contents/Resources"
```
