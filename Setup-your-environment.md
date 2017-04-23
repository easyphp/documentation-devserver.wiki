## Setup your environment

Your files have to be stored in folders that the server knows. Two options: put them directly in the server document root ("`Portable Directory`") or use "`Working Directories`".

### 1. Option 1: "`Portable Directory`"
Use this option if you plan to use `Devserver` as a portable server. That means that `Devserver` is installed on a portable device (USB key, memory stick...) and you use it on several computers (for development, demo, presentation...).

Save your files in this folder: _&lt;server-install-folder&gt;\eds-www_ and open them with your browser thru the `Dashboard`(`Portable Directory` section) or directly at this address: _http:&#47;/127.0.0.1/_ (If you chose a port other than 80 use _http:&#47;/127.0.0.1:8080/_ if 8080 is your port - change the value accordingly).

### 2. Option 2: "`Working Directories`"
* Create the folder in which you want to store your files. This folder can be anywhere on your computer (drive C:, D:...).
* Open the `Dashboard` with your browser (_http:&#47;/127.0.0.1:1111_), click on <kbd>+ add directory</kbd>
* Fill the fields, click on <kbd>save</kbd> and wait a few seconds (servers need to restart if they were running).

Now, you can open your files with your browser thru the `Dashboard`(`Working Directories` section).

### 3. Your first page
There are many suitable code editors (text editors specialised for code with syntax highlighting). You can use Notepad++ (https://notepad-plus-plus.org/), Sublime Text (https://www.sublimetext.com/), Atom (https://atom.io/)...
Steps:
* Open your code editor
* Create a new file
* Type the structure of an HTML page:
```html
<!doctype html>
<html lang="en">
    <head>
    <meta charset="utf-8">
    <title>Your page</title>
    </head>
    <body>
        ...
    </body>
</html>
```
* Add your PHP code (display the date for example):
```php
<?php
echo "The current date is ";
echo date("l F d, Y");
?>
```
Final code:
```html
<!doctype html>
<html lang="en">
    <head>
    <meta charset="utf-8">
    <title>Your page</title>
    </head>
    <body>
    <?php
    echo "The current date is ";
    echo date("l F d, Y");
    ?>
    </body>
</html>
```
* Save your page in the "`Portable Directory`" or in a folder declared in "`Working Directories`". Don't forget to give it the proper extension : `.php`. You can name your file `date.php`. Warning : be sure that your system shows file name extensions (read [this](https://support.microsoft.com/en-us/help/865219/how-to-show-or-hide-file-name-extensions-in-windows-explorer)).
* Open your file with your browser thru the `Dashboard`. Your browser should display something like that:
```
The current date is Sunday April 2, 2017
```

### 4. Reminder
Devserver is not designed to be used as a production server, but as developing server to test your pages offline before moving them on the hosting server. Indeed, Apache for Windows is a test version, and is not guaranteed for an optimal operation (reliability, load rising, ...) contrary to Unix/Linux based platforms.

[WSMETA]
[Title:Setup your environment]
[Description:Setup your environment and create your first page]
[Keywords:devserver,code editor, notepadplusplus, sblime text, atom, php, server, windows]
[/WSMETA]
