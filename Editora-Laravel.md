Aqui explicaremos como podemos integrar la extracción de la editora en un Laravel.

Lo primero que tenemos que hacer es configurar en nuestro laravel Doctrine (http://www.laraveldoctrine.org), para hacer las extracciones de la Editora. Primero añadiremos la libreria en nuestro proyecto:

* composer require "laravel-doctrine/orm:1.2.*"

Una vez tengamos esta libreria instalada, entonces tendremos que añadirla via ServiceProvider en el archi `config/app.php`:

> LaravelDoctrine\ORM\DoctrineServiceProvider::class,

Para crear un archivo de configuración de doctrine podemos ejecutar el siguiente comando, en el terminal:

> php artisan vendor:publish --tag="config"

Una vez tengamos la configuración inicializada, tendremos que crear un ServiceProvider para ejecutar el extract, lo creamos con el siguiente comando:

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
        $this->app['conn_doctrine'] = $em->getConnection();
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
* omatech/editora-extractor
* omatech/editora-utils

Una vez tenemos los paquetes instalados solo tenemos que hacer la configuración inicial.

Debemos incluir esta classe si queremos utilizar el extractor en el controller/model que queramos:

> use Omatech\Editora\Extractor\Extractor;

Para hacer una consulta primero necesitamos configurar la connexión con la base de datos. Aconsejo crearse un Model que tenga como constructor la connexión a la BBDD y asi cada vez que creamos una instancia ya tendremos hecha la conexión.

    public function __construct() {

    if (class_exists('\Doctrine\DBAL\Configuration')){

      $config = new \Doctrine\DBAL\Configuration();

      $connectionParams = array(

          'dbname' => env('DB_DATABASE', 'forge'),

          'user' => env('DB_USERNAME', 'forge'),

          'password' => env('DB_PASSWORD', ''),

          'host' => env('DB_HOST', 'localhost'),

          'driver' => 'pdo_mysql',

          'charset' => 'utf8',

          'driverOptions' => array( 1002 => 'SET NAMES utf8' )

      );

      }

      $this->conn = \Doctrine\DBAL\DriverManager::getConnection($connectionParams, $config);

      \Omatech\Editora\Extractor\EditoraData::set_connection($this->conn);

     }

Para hacer una extracción entonces tendremos que utilizar estas dos lineas:

> $extractor=new Extractor($this->conn);

> $instance=$extractor->extract($query, $params);

En el extract tenemos dos parametros adicionales $output y $ferretizer

$output puede ser: 'array' o 'json' (default 'array')

$ferretizer es booleano y indica si aplicar o no el Ferretize (default true)
