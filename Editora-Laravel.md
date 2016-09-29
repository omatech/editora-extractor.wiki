Aqui explicaremos como podemos integrar la extracción de la editora en el framework de Laravel.

Vamos a incluir las librerias necesarias para hacer el extract.

Añadimos los siguientes paquetes en el composer:

    "require": {
      "php": ">=5.5.9",
      "laravel/framework": "5.2.*",
      "omatech/editora-extractor":"dev-master"
    },
 
Una vez tenemos los paquetes instalados solo tenemos que hacer la configuración inicial. Hemos de añadir el siguiente Service Provider en el archivo `config/app.php`:

Para Editora Extractor:
> Omatech\Editora\Extractor\ExtractorServiceProvider::class,

Para Editora Utils
> Omatech\Editora\Utils\EditoraUtilsServiceProvider::class,

Para hacer una extracción entonces tendremos que utilizar estas dos lineas:

Extractor:
> App::make('Extractor')->extract($query, $params,'array',false)

Utils:
> App::make('Editora')->get_nice_from_id(ID_INSTANCE, CODE_LANG)


Ejemplo:
    
    public function example($inst_id = null){
      $lang = App::getLocale();
      $params = ['id' => $inst_id, 'lang' => $lang, 'debug'=>false, 'metadata' => true];
      $query='query FetchMenuQuery ($id:Int, $lang:String, $debug:Boolean) {
        instance(id: $id, lang: $lang, debug: $debug) {
          id nom_intern link class_id all_values {atri_tag text_val num_val}
        }
      }';
      return App::make('Extractor')->extract($query, $params,'array',false);
    }

En el extract tenemos dos parametros adicionales $output y $ferretizer

$output puede ser: 'array' o 'json' (default 'array')

$ferretizer es booleano y indica si aplicar o no el Ferretize (default true)
