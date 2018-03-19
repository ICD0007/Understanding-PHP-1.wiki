# Understanding-PHP-1!
## Lets first try to understand some basics
whenever a user asks to view a **web page** in their browser: 
* it requests the page from a web server, and receives the page in response, via the HTTP protocol. 
* Where a page contains PHP script, the **web server** may first call upon the **PHP engine** to process the code and, if required, request data from a **MySQL database** before sending the response to the browser.

![cloud-1](http://i67.tinypic.com/23v0qw4.png)
 
## What is PHP?
* PHP is a widely-used general purpose scripting language that is especially suited for web development
* Created by programmer, Rasmus Ledorf ( as a set of scripts to maintain his website that he released as "Personal Home 
 Page Tools (PHP Tools) version 1.0" on June 8, 1995.
* These were extended in Version 2 release in 1997. 
* The name was changed to "PHP:Hypertext Preprocessor" in Version 3 in 1998
* By 2000, PHP4 was release, powered by the new Zend engine, a virtual machine
* The releases have continued. The current version in PHP7
* can be embedded into HTML

## PHP variable
* A variable is a container that stores values, values can be of any PHP supported data types

![Variable](http://i68.tinypic.com/63uhvr.jpg)

See more in Clever Techie File




## Embedding PHP Script

Launch a plain text editor and create a valid barebones HTML5 document with an empty body section, as below:

`<!DOCTYPE html>`
`<html lang="en">`
<head><meta charset="UTF-8">
	<title>Web Tech Understanding PHP 1</title>
</head>
<body>

</body>
</html>

Now, insert tags into the body section to contain PHP code 
`<?php`

`?>`