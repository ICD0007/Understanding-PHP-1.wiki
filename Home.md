# Understanding-PHP-1!
## Lets first try to understand some basics
### First about How HTML, PHP & MYSQL Work

![pic1](http://i65.tinypic.com/302uwxw.png)


Whenever a user asks to view a **web page** in their browser: 
* it requests the page from a web server, and receives the page in response, via the HTTP protocol. 
* Where a page contains PHP script, the **web server** may first call upon the **PHP engine** to process the code and, if required, request data from a **MySQL database** before sending the response to the browser.

![cloud-1](http://i67.tinypic.com/23v0qw4.png)

 
## What is PHP?
* PHP is a programming language. 
* PHP stands for PHP: Hypertext Preprocessor. 
* It is a recursive acronym because it references itself.
* Its like JavaScript in the sense that you spend most of your time dealing with values and making decisions about which path through your code should be followed at any given time.
* Its also like HTML in that, you habe to deal with output (tags that your users view through the lens of their web browsers)

## A Bit of History
* PHP is a widely-used general purpose scripting language that is especially suited for web development
* Created by programmer, Rasmus Ledorf ( as a set of scripts to maintain his website that he released as "Personal Home 
 Page Tools (PHP Tools) version 1.0" on June 8, 1995.
* These were extended in Version 2 release in 1997. 
* The name was changed to "PHP:Hypertext Preprocessor" in Version 3 in 1998
* By 2000, PHP4 was release, powered by the new Zend engine, a virtual machine
* The releases have continued. The current version in PHP7
 

## What PHP and MySQL can Do
* PHP can handle **payment processing** on its own and it can **connect with services** like _PayPal_ and _Google Chechout_.
* PHP can **store**  and **load images** from a database or a file system and give you the ability to **log users in** and **out** as well as **control what they see throughout your application**.
* PHP can do everything from **grabbing a username** based on a user ID to **storing the details** about financial transactions to actually **creating tables** and **updating their structures** 
* can be embedded into HTML
* PHP can easily connect to MySQL.

## Like JavaScript; But JavaScript is Loose, PHP is less so
* You have all written some JavaScript
* JavaScript lets you get away with with just about anything. You can occasionally leave semicolons; you can use brackets, or not; you can use the _var_ keyword
* PHP makes you learn a little more structure; its consistent

## PHP is interpreted
* PHP code comes in the form of scripts, which are plain text files that you create and fill with code
* PHP uses lots of dollar signs ($) and keywords such as mysql_query; echo
* The PHP interpreter is a piece of software on your web server that reads your script and makes sense of it, giving the web server output and directions about where to go or how to handle a user's form field entries.
* The script is interpreted one line at a time

## PHP Comes in Remote and Local
* PHP is not part of your browser
* PHP is on a web server. The web server interacts with the PHP interpreter. When a request is sent to a web server, the server returns HTML (and CSS and JavaScript) and passes PHP request unto the PHP interpreter.

### Going Local
* In the lab session, you will learn how to set up the Stack on your computer and get it running locally.

## PHP Data Types
* **String**:`<?php $x = "Hello world!";$y = 'Hello world!';echo $x;echo "<br>"; echo $y;?>`
* **Integer**:` <?php $x = 5985;var_dump($x);?>`
* **Float/Double**: `<?php $x = 10.365;var_dump($x);?>`
* **Boolean**: `<?php $x = true; $y = false; ?>`
* **Array**: `<?php $cars = array("Ferrari","Kia","Toyota");var_dump($cars);?>`



