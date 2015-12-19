## First Class Function in PHP

```php
<?php
   function debu() {
     $counter = 1;
      function chiku() {
        global $counter;
        $counter++;
        echo "I am Chiku".$counter . "<br>";
      }
      echo "I am Debu<br>";
      return chiku;
   }
   
   $d = debu();
   $d();
   $d();
  $d();
?>
```

## List of Tutorials for Learning OOPS in PHP

+ http://code.tutsplus.com/tutorials/object-oriented-php-for-beginners--net-12762

+ http://www.sitepoint.com/using-traits-in-php-5-4/

+ http://research.quanbit.com/2013/01/14/a-small-introduction-to-php-traits/

+ http://www.developer.com/lang/php/article.php/3604111/PHP-5-OOP-Interfaces-Abstract-Classes-and-the-Adapter-Pattern.htm

+ http://www.techflirt.com/tutorials/oop-in-php/abstract-classes-interface.html​

## Learning Data Structure in PHP

+ http://www.w3schools.com/php/php_arrays.asp

## Tooling in PHP

+ http://www.smashingmagazine.com/2009/01/20/50-extremely-useful-php-tools/

+ http://blog.calevans.com/2009/02/09/5-tools-every-php-developer-should-master/

+ http://codegeekz.com/10-best-php-tools-for-developers/

+ http://codegeekz.com/10-best-php-tools-for-developers/

+ http://code.tutsplus.com/tutorials/easy-package-management-with-composer--net-25530

## Module Management

+ http://www.sitepoint.com/php-53-namespaces-basics/

+ http://daylerees.com/php-namespaces-explained

## Web Development

+ http://php.dzone.com/news/top-10-php-frameworks

+ http://stackoverflow.com/questions/108699/good-php-orm-library

+ http://www.androidhive.info/2014/01/how-to-create-rest-api-for-android-app-using-php-slim-and-mysql-day-12-2/

+ http://code.tutsplus.com/tutorials/a-beginners-guide-to-http-and-rest--net-16340

+ http://phphttpclient.com/