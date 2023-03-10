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

`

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

` 