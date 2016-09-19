Aqui explicaremos como podemos integrar la extracción de la editora en el framework de Laravel.

Para tener instanciado el objeto en todo el proyecto, tendremos que crear un ServiceProvider para ejecutar el extract, lo creamos con el siguiente comando:

> php artisan make:provider ExtractorProvider

Y en este archivo añadimos lo siguiente:

    /**
     * Indicates if loading of the provider is deferred.
     *
     * @var bool
     */
    protected $defer = true;

    var $conn;

    /**
     * Bootstrap the application services.
     *
     * @return void
     */
    public function boot(EntityManagerInterface $em)
    {
        $this->app['conn_doctrine'] = [
            'dbname' => env('DB_DATABASE', 'forge'),
            'dbuser' => env('DB_USERNAME', 'forge'),
            'dbpass' => env('DB_PASSWORD', ''),
            'dbhost' => env('DB_HOST', 'localhost'),
        ];
    }

    /**
     * Register the application services.
     *
     * @return void
     */
    public function register()
    {
        $this->app->bind('extractor', function ($app) {
            return new Extractor($app['conn_doctrine']);
        });
    }

En este punto ya tendremos la configuración inicial hecha, ahora vamos a incluir las librerias necesarias para hacer el extract.

Añadimos los siguientes paquetes en el composer:
> omatech/editora-extractor

> omatech/editora-utils

Una vez tenemos los paquetes instalados solo tenemos que hacer la configuración inicial.

Para hacer una extracción entonces tendremos que utilizar estas dos lineas:

> App::make('extractor')->extract($query, $params,'array',false)

Ejemplo:
    
    public function example($inst_id = null){
      $lang = App::getLocale();
      $params = ['id' => $inst_id, 'lang' => $lang, 'debug'=>false, 'metadata' => true];
      $query='query FetchMenuQuery ($id:Int, $lang:String, $debug:Boolean) {
        instance(id: $id, lang: $lang, debug: $debug) {
          id nom_intern link class_id all_values {atri_tag text_val num_val}
        }
      }';
      return App::make('extractor')->extract($query, $params,'array',false);
    }

En el extract tenemos dos parametros adicionales $output y $ferretizer

$output puede ser: 'array' o 'json' (default 'array')

$ferretizer es booleano y indica si aplicar o no el Ferretize (default true)
