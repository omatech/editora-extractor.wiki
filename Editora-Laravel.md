Aqui explicaremos como podemos integrar la extracción de la editora en un Laravel.

Añadimos los siguientes paquetes en el composer:
* omatech/editora-extractor
* omatech/editora-utils

Una vez tenemos los paquetes instalados solo tenemos que hacer la configuración inicial.

Debemos incluir esta classe si queremos utilizar el extractor en el controller/model que queramos:

`use Omatech\Editora\Extractor\Extractor;`

