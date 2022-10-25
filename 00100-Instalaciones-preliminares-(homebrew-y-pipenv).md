# [Homebrew](https://brew.sh/index_es) 
Homebrew es un gestor de paquetes para macOS. ¿Y qué es eso del gestor de paquetes? Es una herramienta que nos permite instalar desde la terminal herramientas o complementos que no vengan de serie en el Mac. 
## Instalar
Pega este código en una ventana del Terminal.
~~~
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" 
~~~
### **Posibles errores**
_¡Instalación exitosa! y advertencia: /opt/homebrew/bin no está en su RUTA_ [Fuente Stack Overflow](https://stackoverflow.com/questions/66666134/how-to-install-homebrew-on-m1-mac)

* Luego cree .zshrc en el directorio de inicio (si aún no se creó). Simplemente ejecute en la terminal:
~~~
touch ~/.zshrc
~~~
* Luego ábralo para editarlo con TextEdit (Es un archivo oculto. Puede mostrar archivos ocultos con shift + comando + .)

* Agregue esta línea al final de .zshrc
~~~
export PATH=/opt/homebrew/bin:$PATH
~~~
* Ejecute este comando en la terminal para que esté disponible:
~~~
source ~/.zshrc
~~~
* Ahora simplemente ejecute este comando para asegurarse de que todo funcione:
~~~
brew help
~~~
* Esto me funciona para encaminar homebrew de forma permanente.

_**O hacer:**_

- Add Homebrew to your PATH in ~/.zprofile:
~~~
    echo 'eval $(/opt/homebrew/bin/brew shellenv)' >> ~/.zprofile
    eval $(/opt/homebrew/bin/brew shellenv)
~~~
# [pipenv](https://formulae.brew.sh/formula/pipenv) 
Gestor de entornos virtuales Python que nos unifica y gestiona tanto Virtualenv como Pip. Pipenv funciona en Windows, Linux y Mac; y en todos los sistemas operativos funciona exactamente igual.
## Instalar pipenv
Comando de instalación:
~~~
brew install pipenv
~~~~

