### PHP гэж юу вэ? [дэлгэрэнгүй](https://github.com/biligunb/qplugin/wiki/1-About-PHP)
   - _Script_ маягийн хэл ба ялангуяа _HTML_ кодчилолд суурилж вэб хөгжүүлэлтэнд хэрэглэгддэг хэл юм.
   - _PHP -> Personal Home Page_ гэсэн үгийн товчлол байсан бөгөөд РНР 3-с хойш **PHP: Hypertext Preprocessor**  болсон
   - Нээлттэй эхийн (Open Source) бөгөөд ихэвчлэн вэб сервер дээр суурилагдан ажилладаг бөгөөд сервер дээр хөрвүүлэгдсэний дараа РНР кодоос HTML хуудас бүтээгдэн бидэнд харагддаг

## What is a PHP File?

- PHP files can contain text, CSS, JavaScript, HTML, and PHP code
- PHP code is executed on the server, and the result is returned to the browser as plain HTML
- PHP files have extension ".php"

## What Can PHP Do?
- PHP can generate dynamic page content
- PHP can create, open, read, write, delete, and close files on the server
- PHP can collect form data
- PHP can send and receive cookies
- PHP can add, delete, modify data in your database
- PHP can be used to control user-access
- PHP can encrypt data

## What is $this in PHP?

In PHP, "this" keyword references the current object of the class.
The "this" keyword is only available within a class. It doesn’t exist outside of the class. If you attempt to use the $this outside of a class, you’ll get an error.
```php
<?php
  $this->property
  $this->method()
?>
```
```php
public $balance;
public function deposit($amount)
  {
    if ($amount > 0) {
        $this->balance += $amount;
    }
  }
```

## echo

```php
<?php
  $txt1 = "qpay";
  $txt2 = "qpay app";
  $x = 5;
  $y = 4;

  echo "<h2>" . $txt1 . "</h2>";
  echo "downlaod " . $txt2 . "<br>";
  echo $x + $y;

  //result
  qpay
  downlaod qpay app
  9 
?>
```

## if, else, elseif

```php
<?php
  $t = date("H");

  if ($t < "10") {
    echo "Have a good morning!";
  } elseif ($t < "20") {
    echo "Have a good day!";
  } else {
    echo "Have a good night!";
  }
?>
```

## function

```php
<?php
function addNumbers(int $a, int $b) {
return $a + $b;
}
echo addNumbers(5, 10); 
?>

```

## array
```php
<?php
  $cars = array("Volvo", "BMW", "Toyota");
  echo count($cars);
?>
```

## array into a JSON object
```php
<?php
  $age = array("Peter"=>35, "Ben"=>37, "Joe"=>43);

  echo json_encode($age);

  //result
  //{"Peter":35,"Ben":37,"Joe":43}
?>
```
## JSON data into a PHP object
```php
<?php
  $jsonobj = '{"Peter":35,"Ben":37,"Joe":43}';
  
  //var_dump($test); -> string(11) “Hello world”
  var_dump(json_decode($jsonobj));
?>
```

## PHP Global Variables

```php
$GLOBALS
$_SERVER
$_REQUEST
$_POST
$_GET
$_FILES
$_ENV
$_COOKIE
$_SESSION
```
```php
<?php
  //localhost:8000/?name=Muugii
  $name = $_GET['name'];
  //$_POST['name'];

  if ($name == null) {
    $name = 'guest';
  }
  echo "$name";
  // muugii
?>
```


