# TEST DRIVEN  DEVELOPMENT
**writing test cases before the actual feature or function is written.**

## [phpunit assertions](https://docs.phpunit.de/en/9.5/assertions.html#appendixes-assertions)

## [Example 1](https://github.com/Zubs/php-testing)

### Basic Assertion methods that can be used on normal testing. 
> * `assertSame(mixed $expected, mixed $actual[, string $message = ''])`
> * `assertStringContainsStringIgnoringCase(string $needle, string $haystack[, string $message = ''])`
> * `assertIsString($actual[, $message = ''])`
> * `assertContains(mixed $needle, iterable $haystack[, string $message = ''])`
> * `assertCount($expectedCount, $haystack[, string $message = ''])`
> * `assertEmpty(mixed $actual[, string $message = ''])`

## Example 2
![Car](https://user-images.githubusercontent.com/47414060/224594603-0f653018-312c-41f8-9b06-a3e0e8ad4f8e.png)

![CarTest](https://user-images.githubusercontent.com/47414060/224594612-be82cbe4-6b56-4166-a27d-ef3f18852e98.png)

![test-run](https://user-images.githubusercontent.com/47414060/224594622-4c3a98ac-f830-46c2-a7cf-bf8db6f129c0.png)




## Example 3

Let's say you want to create a class called Calculator that has a method called add which adds two numbers together
First, create a file called CalculatorTest.php and include the PHPUnit testing framework. 

```php
<?php

use PHPUnit\Framework\TestCase;

class CalculatorTest extends TestCase
{
    // tests go here
}
```

Next, add a test method to the CalculatorTest class. The test method should create an instance of the Calculator class, call the add method with two numbers, and assert that the result is correct.

```php
public function testAdd()
{
    $calculator = new Calculator();
    $result = $calculator->add(2, 3);
    $this->assertEquals(5, $result);
}

```

Now, when you run the test, it will fail because you haven't implemented the Calculator class yet.

To implement the Calculator class, create a file called Calculator.php. In that file, define the Calculator class and the add method.

```php

<?php

class Calculator
{
    public function add($a, $b)
    {
        return $a + $b;
    }
}

```

Now, when you run the test again, it should pass.

To add more tests, simply add more test methods to the CalculatorTest class. For example, you could add a test method for subtracting two numbers:

```php

public function testSubtract()
{
    $calculator = new Calculator();
    $result = $calculator->subtract(5, 3);
    $this->assertEquals(2, $result);
}

```

And then implement the subtract method in the Calculator class:

```php

public function subtract($a, $b)
{
    return $a - $b;
}

```

By writing tests before you write the code, you can ensure that your code works as expected and avoid introducing bugs when making changes.