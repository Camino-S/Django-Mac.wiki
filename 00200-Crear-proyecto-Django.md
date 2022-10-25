# Crear entorno virtual (usamos pipenv)
Vamos a crear un proyecto ejemplo en la carpeta mis Documentos.

1. Ir a la carpeta mis documentos
~~~
cd ~/Documents
~~~
2. Crear una carpeta nueva con el nombre del proyecto e ingresar en ella
~~~
mkdir nombreProyecto && cd nombreProyecto
~~~
3. Crear el entorno virtual con pipenv. 
~~~
pipenv shell 
~~~
La primera vez de ejecutar este comando el entorno virtual se crea y se activa. Si ya se ha ejecutado antes solamente se activa.

_**Posible mensaje de error: ERROR:: --system is intended to be used for pre-existing Pipfile installation, not installation of specific packages. Aborting.**_

Esto es porque has borrado una carpeta en la que había un entorno virtual e intentas volver a crearlo con el mismo nombre.

**SOLUCIÓN:**

`pipenv --venv` Dentro de la carpeta que te da error para encontrar la carpeta asociada a ese entorno virtual. Pongamos que el proyecto se llama app_recordatorio2. El resultado será algo como esto `.local/share/virtualenvs/app_recordatorio2-Uyx8WBV-`

~~~
~/.local/share/virtualenvs/
rm -r app_recordatorio2-Uyx8WBV-
~~~
4. Instalar las librerías. En este caso solo instalaré Django. `pipenv graph` Comprueba que tienes instalado en tu entorno virtual
~~~
pipenv install django
~~~
5. Iniciar el proyecto
~~~
django-admin startproject app_recordatorio2
~~~