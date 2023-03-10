Welcome to the Review wiki!
# DESING PATTERNS
##  **CREATIONAL DESIGN PATTERNS**
> - focus on the ways of creating, objects and used when taking decisions in the time of instantiation.
> - to reduce complexities and increase clarities in an ordered manner.
> - software dev can improve the design and implementation of software systems for flexibility, efficiency, and easier of maintenance.

###  Examples
>  ## SINGLETON PATTERN
> >  - only one instance of a class is created and provides a global point of access to the instance.
> >  - class that needs to be instantiated once throughout the entire program.
> >  - example is a Logger class that records the logs in the system, the class should be instantiated once, or the system doesn't need multiple instances of this class.
> >  - is a way to ensure that only one instance of a particular class is created and that it can be accessed globally.

>  ## FACTORY PATTERN
> > - provides a way to create objects without specifying the exact class of object that will be created.
> > - example is if you need a class for different types of vehicles, you will just need one class e.g. VehicleFactory, and an interface that will be implemented in VehicleFactory, the interface will be the mediator on the different vehicles you wanted to create. 
> > - promotes the usage of creating common interface regadless of implementations.


```php
interface Vehicle {
    public function getType(): string;
}

class Car implements Vehicle {
    public function getType(): string {
        return 'Car';
    }
}

class Truck implements Vehicle {
    public function getType(): string {
        return 'Truck';
    }
}

class Motorcycle implements Vehicle {
    public function getType(): string {
        return 'Motorcycle';
    }
}

class VehicleFactory {
    public static function create(string $vehicleType): Vehicle {
        switch ($vehicleType) {
            case 'car':
                return new Car();
            case 'truck':
                return new Truck();
            case 'motorcycle':
                return new Motorcycle();
            default:
                throw new InvalidArgumentException("Invalid vehicle type");
        }
    }
}

// Usage:
$car = VehicleFactory::create('car');
$truck = VehicleFactory::create('truck');
$motorcycle = VehicleFactory::create('motorcycle');

echo $car->getType(); // Output: Car
echo $truck->getType(); // Output: Truck
echo $motorcycle->getType(); // Output: Motorcycle

```

>  ## ABSTRACT FACTORY PATTERN
> > - provides an interface for a family of related objects, without specifying the concrete class that will be instantiated.
> > - example is you want to create a class that will define the different furniture like chairs, tables, and sofas. But this furniture should be divided or categorized into traditional, modern, and colonial furniture. this furniture will belong to appropriate categories using a common interface.


```php
interface FurnitureFactory {
    public function createChair(): Chair;
    public function createTable(): Table;
    public function createSofa(): Sofa;
}

interface Chair {
    public function sit(): string;
}

interface Table {
    public function put(): string;
}

interface Sofa {
    public function lieDown(): string;
}

class ModernFurnitureFactory implements FurnitureFactory {
    public function createChair(): Chair {
        return new ModernChair();
    }

    public function createTable(): Table {
        return new ModernTable();
    }

    public function createSofa(): Sofa {
        return new ModernSofa();
    }
}

class TraditionalFurnitureFactory implements FurnitureFactory {
    public function createChair(): Chair {
        return new TraditionalChair();
    }

    public function createTable(): Table {
        return new TraditionalTable();
    }

    public function createSofa(): Sofa {
        return new TraditionalSofa();
    }
}

class ModernChair implements Chair {
    public function sit(): string {
        return 'Sitting on a modern chair';
    }
}

class ModernTable implements Table {
    public function put(): string {
        return 'Putting things on a modern table';
    }
}

class ModernSofa implements Sofa {
    public function lieDown(): string {
        return 'Lying down on a modern sofa';
    }
}

class TraditionalChair implements Chair {
    public function sit(): string {
        return 'Sitting on a traditional chair';
    }
}

class TraditionalTable implements Table {
    public function put(): string {
        return 'Putting things on a traditional table';
    }
}

class TraditionalSofa implements Sofa {
    public function lieDown(): string {
        return 'Lying down on a traditional sofa';
    }
}

// Usage:
$modernFactory = new ModernFurnitureFactory();
$traditionalFactory = new TraditionalFurnitureFactory();

$modernChair = $modernFactory->createChair();
$modernTable = $modernFactory->createTable();
$modernSofa = $modernFactory->createSofa();

$traditionalChair = $traditionalFactory->createChair();
$traditionalTable = $traditionalFactory->createTable();
$traditionalSofa = $traditionalFactory->createSofa();

echo $modernChair->sit(); // Output: Sitting on a modern chair
echo $modernTable->put(); // Output: Putting things on a modern table
echo $modernSofa->lieDown(); // Output: Lying down on a modern sofa

echo $traditionalChair->sit(); // Output: Sitting on a traditional chair
echo $traditionalTable->put(); // Output: Putting things on a traditional table
echo $traditionalSofa->lieDown(); // Output: Lying down on a traditional sofa

```


>  ## PROTOTYPE PATTERN
> > - involves creating new objects by cloning existing objects rather than creating them from scratch.
> > - it is useful when creating new objects is complex, or when there are many different types of objects that have similar properties and methods. 
> > - by using a prototype object as a starting point, it can avoid the cost and complexity of creating new objects from scratch everytime we need one.

```php

abstract class Shape {
    protected $id;
    protected $type;

    abstract public function draw();

    public function getId() {
        return $this->id;
    }

    public function getType() {
        return $this->type;
    }

    public function setId($id) {
        $this->id = $id;
    }
}

class Circle extends Shape {
    public function __construct() {
        $this->type = 'Circle';
    }

    public function draw() {
        echo "Drawing a circle";
    }
}

class Rectangle extends Shape {
    public function __construct() {
        $this->type = 'Rectangle';
    }

    public function draw() {
        echo "Drawing a rectangle";
    }
}

class ShapeCache {
    private static $shapeMap = [];

    public static function getShape($shapeId) {
        $cachedShape = self::$shapeMap[$shapeId];
        return clone $cachedShape;
    }

    public static function loadCache() {
        $circle = new Circle();
        $circle->setId('1');
        self::$shapeMap[$circle->getId()] = $circle;

        $rectangle = new Rectangle();
        $rectangle->setId('2');
        self::$shapeMap[$rectangle->getId()] = $rectangle;
    }
}

// Usage:
ShapeCache::loadCache();

$clonedCircle = ShapeCache::getShape('1');
echo "Cloned Circle Type: " . $clonedCircle->getType(); // Output: Cloned Circle Type: Circle

$clonedRectangle = ShapeCache::getShape('2');
echo "Cloned Rectangle Type: " . $clonedRectangle->getType(); // Output: Cloned Rectangle Type: Rectangle
abstract class Shape {
    protected $id;
    protected $type;

    abstract public function draw();

    public function getId() {
        return $this->id;
    }

    public function getType() {
        return $this->type;
    }

    public function setId($id) {
        $this->id = $id;
    }
}

class Circle extends Shape {
    public function __construct() {
        $this->type = 'Circle';
    }

    public function draw() {
        echo "Drawing a circle";
    }
}

class Rectangle extends Shape {
    public function __construct() {
        $this->type = 'Rectangle';
    }

    public function draw() {
        echo "Drawing a rectangle";
    }
}

class ShapeCache {
    private static $shapeMap = [];

    public static function getShape($shapeId) {
        $cachedShape = self::$shapeMap[$shapeId];
        return clone $cachedShape;
    }

    public static function loadCache() {
        $circle = new Circle();
        $circle->setId('1');
        self::$shapeMap[$circle->getId()] = $circle;

        $rectangle = new Rectangle();
        $rectangle->setId('2');
        self::$shapeMap[$rectangle->getId()] = $rectangle;
    }
}

// Usage:
ShapeCache::loadCache();

$clonedCircle = ShapeCache::getShape('1');
echo "Cloned Circle Type: " . $clonedCircle->getType(); // Output: Cloned Circle Type: Circle

$clonedRectangle = ShapeCache::getShape('2');
echo "Cloned Rectangle Type: " . $clonedRectangle->getType(); // Output: Cloned Rectangle Type: Rectangle

```

>  ## BUILDER PATTERN
> > -  used to create complex objects by breaking down the construction process into smaller, simpler steps. 
> > -  used to create complex objects by breaking down the construction process into smaller, simpler steps. 
> > - to create a new object using the Builder Pattern, we first create an instance of the builder class, and then call its methods to set the properties of the object we want to create. We then call a build method on the builder class to create the object, which is returned to us.
> > - can help simplify object creation and improve code readability and maintainability by breaking down the construction process into smaller, simpler steps.

```php

class Pizza
{
    private $size;
    private $cheese;
    private $pepperoni;
    private $mushrooms;

    public function setSize($size)
    {
        $this->size = $size;
    }

    public function setCheese($cheese)
    {
        $this->cheese = $cheese;
    }

    public function setPepperoni($pepperoni)
    {
        $this->pepperoni = $pepperoni;
    }

    public function setMushrooms($mushrooms)
    {
        $this->mushrooms = $mushrooms;
    }
}

interface PizzaBuilder
{
    public function setSize();
    public function setCheese();
    public function setPepperoni();
    public function setMushrooms();
    public function build();
}

class VeggiePizzaBuilder implements PizzaBuilder
{
    private $pizza;

    public function __construct()
    {
        $this->pizza = new Pizza();
    }

    public function setSize()
    {
        $this->pizza->setSize('medium');
    }

    public function setCheese()
    {
        $this->pizza->setCheese(true);
    }

    public function setPepperoni()
    {
        // Veggie pizzas don't have pepperoni
    }

    public function setMushrooms()
    {
        $this->pizza->setMushrooms(true);
    }

    public function build()
    {
        return $this->pizza;
    }
}

class PizzaMaker
{
    private $builder;

    public function __construct(PizzaBuilder $builder)
    {
        $this->builder = $builder;
    }

    public function makePizza()
    {
        $this->builder->setSize();
        $this->builder->setCheese();
        $this->builder->setPepperoni();
        $this->builder->setMushrooms();

        return $this->builder->build();
    }
}

// Usage:
$veggiePizzaBuilder = new VeggiePizzaBuilder();
$pizzaMaker = new PizzaMaker($veggiePizzaBuilder);
$pizza = $pizzaMaker->makePizza();


```

>  ## OBJECT POOL PATTERN
> > -  used to manage a pool of reusable objects.
> > - basic idea is to create a pool of pre-initialized objects that can be reused multiple times, instead of creating and destroying new objects every time they are needed.
> > - EXAMPLE is if we have an interface called Connection that defines methods for querying a database and closing the connection. We also have a concrete implementation of the Connection interface called MySqlConnection, which represents a connection to a MySQL database.
> > - We then have a ConnectionPool class that manages a pool of Connection objects. The getConnection method of the ConnectionPool class checks if there are any available connections in the pool. If there are, it returns one of them. If not, it creates a new MySqlConnection object and returns it.
> > - The releaseConnection method of the ConnectionPool class adds a connection back to the pool when it is no longer needed.

```php
interface Connection
{
    public function query($sql);
    public function close();
}

class MySqlConnection implements Connection
{
    private $host;
    private $username;
    private $password;
    private $database;

    public function __construct($host, $username, $password, $database)
    {
        $this->host = $host;
        $this->username = $username;
        $this->password = $password;
        $this->database = $database;

        // Connect to the database
        // ...
    }

    public function query($sql)
    {
        // Execute the SQL query
        // ...
    }

    public function close()
    {
        // Close the database connection
        // ...
    }
}

class ConnectionPool
{
    private $connections = [];
    private $maxConnections;

    public function __construct($maxConnections)
    {
        $this->maxConnections = $maxConnections;
    }

    public function getConnection()
    {
        if (!empty($this->connections)) {
            // If there is an available connection in the pool, use it
            return array_pop($this->connections);
        }

        if (count($this->connections) < $this->maxConnections) {
            // If the pool is not yet full, create a new connection and use it
            return $this->createConnection();
        }

        // If the pool is full and there are no available connections, throw an exception
        throw new Exception('Connection pool is full');
    }

    public function releaseConnection(Connection $connection)
    {
        // Add the connection back to the pool
        $this->connections[] = $connection;
    }

    private function createConnection()
    {
        return new MySqlConnection('localhost', 'username', 'password', 'database');
    }
}

// Usage:
$pool = new ConnectionPool(5);

// Get a connection from the pool
$connection1 = $pool->getConnection();

// Use the connection to query the database
$connection1->query('SELECT * FROM users');

// Release the connection back to the pool
$pool->releaseConnection($connection1);

// Get another connection from the pool
$connection2 = $pool->getConnection();

// Use the connection to query the database
$connection2->query('SELECT * FROM orders');

// Release the connection back to the pool
$pool->releaseConnection($connection2);


```




