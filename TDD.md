# TEST DRIVEN  DEVELOPMENT
_ writing test cases before the actual feature or function is written. _

## [phpunit assertions](https://docs.phpunit.de/en/9.5/assertions.html#appendixes-assertions)

## [Example 1](https://github.com/Zubs/php-testing)

## Example 2

Let's say you want to create a class called Calculator that has a method called add which adds two numbers together. You can use TDD to ensure that the add method works as expected.

First, create a file called CalculatorTest.php and include the PHPUnit testing framework. PHPUnit is a popular testing framework for PHP.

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