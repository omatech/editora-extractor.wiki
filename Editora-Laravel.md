Aqui explicaremos como podemos integrar la extracción de la editora en un Laravel.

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
