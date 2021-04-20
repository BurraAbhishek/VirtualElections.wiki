The following instructions outline how to set up your development environment on Windows to run this app or contribute to this repository.

## Getting Help

If you face any issues while setting up your development environment, open a suitable issue on the main repository.

## Pre-requisites

### Software
* A `text editor` for writing code. Notepad is sufficient.
* A `web browser` to run the application. A modern web browser like Google Chrome, Mozilla Firefox, or Microsoft Edge is recommended. If you are using Internet Explorer, note that only Internet Explorer 11 is supported because other versions do not support CSS flexbox.
* A `web server` to host the web application. This application won't work on the `file:///` protocol because it uses a database. You can run this application locally using `localhost`. 
* Modern versions of `PHP`.
* An `SQL database`, because the database is an SQL database. 
* `git`, if you want to write code for this application

### Installing software:
1. Text Editor
    - You don't really require a text editor. Notepad is pre-installed with Windows. You can skip this step.
    - Alternatively you might want to install an IDE to write code easily. You can install any IDE of your choice.
2. Web Browser
    - If you already have a modern version of Google Chrome, Microsoft Edge (Chromium), Internet Explorer 11, or Mozilla Firefox, you can skip this step.
    - Otherwise, it is recommended to install any of these browser(s). You might need them for day-to-day browsing activities, so think about it!
3. A web server
    - For those who are new to SQL-based website development, [XAMPP](https://www.apachefriends.org/index.html) and [WampServer](https://www.wampserver.com/en/) are two very popular choices. You can install any one of them and get started.
4. Git
    - If you want to run this application without any version control, you can skip this step.
    - If you are writing code for this application, it is recommended to have [git](https://git-scm.com/) installed.
 
## Getting started

1. After installing all the pre-requisites, either download this repository, or clone it using: 
```
$ git clone https://github.com/BurraAbhishek/VirtualElections.git
```
Clone the repository to the project folder.
    - If you're using `XAMPP`, clone it to `XAMPP\htdocs` folder.
    - If you're using `WampServer`, clone it to `wamp\www` or `wamp64\www` depending on the installed version (32-bit or 64-bit) of WampServer.

2. Start your web server. 
    - If you're using `XAMPP`, Start `Apache` and `MySQL` modules.
    - If you're using `WampServer`, start all services and ensure that the system tray icon is **green**.

3. Open a web browser, and type `localhost`. If a welcome screen appears, then your local web server was successfully installed.

4. Navigate to PHPMyAdmin (This instruction applies if you have PHPMyAdmin, XAMPP or WampServer installed). Otherwise, open your SQL Database manager.

5. Go to 'Import'. We have to import the database. 
 
6. Navigate to the project directory and go to `\src\db\virtualelection.sql`. This is where our database is stored. Leave all other settings unchanged (for PHPMyAdmin, otherwise, it depends on your SQL Database manager) and select `Go`. (Import the database).

7. Verify that the database is imported by checking if there is a database called `virtualelection`. If you can see the database (assuming that you don't already have a database called `virtualelection` before all this setup), the import is successful.

8. Type `localhost/VirtualElections/src/main.html` in the address bar of your browser (the location of the repository, assuming that the folder is called `VirtualElections`. If you can see the main page, then you're all ready!