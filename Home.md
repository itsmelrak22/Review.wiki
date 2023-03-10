Welcome to the Review wiki!
# DESING PATTERNS
##  **CREATIONAL DESIGN PATTERNS**
> - focus on the ways of creating, objects and used when taking decisions in the time of instantiation.
> - to reduce complexities and increase clarities in an ordered manner.
> - software dev can improve the design and implementation of software systems for flexibility, efficiency, and easier of maintenance.

###  Examples
>  * SINGLETON PATTERN
> >  - only one instance of a class is created and provides a global point of access to the instance.
> >  - class that needs to be instantiated once throughout the entire program.
> >  - example is a Logger class that records the logs in the system, the class should be instantiated once, or the system doesn't need multiple instances of this class.
> >  - is a way to ensure that only one instance of a particular class is created and that it can be accessed globally.

>  * FACTORY PATTERN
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

>  * ABSTRACT FACTORY PATTERN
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


>  * PROTOTYPE PATTERN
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
