# Assignment #2 - Dynamic website using PHP and MySQL

## Abstract
This project is a dynamic website written in PHP and MySQL. Websites consists of 3 pages total, one for registration, one for logging in and the dashboard which can be accessed only if the user is registered. On the dashboard, message is displayed to the currently logged in user and a button to fetch all users and display them in a table.

## Introduction
In this project we covered the basics of how to make a dynamic website using PHP and MySQL. First, we had to install XAMPP, which is an apache server that allows us to run PHP locally. After successful installation of XAMP, we run Apache server and MySQL and visit localhost/phpmyadmin/index.php and we create the database for our project named "user_registration" and table named "users" which has id, name, email, token and password as its columns. By creating a database, we have prepared everything we need to be able to connect our frontend with the database.

Next, we visit C:\xampp\htdocs where we create new folder for our project, and open it in an IDE of choice. In my case, I opened it in Visual Studio Code. That's where our project lives and everything we do will be located in this folder. In the root directory, we create signup.php, login.php and index.php files, where register form, login form and dashboard will be located. We also create style.css and link it to our pages as external css file. It is worth mentioning that Bootstrap CSS framework was used, simply because it saves on time on writing unnecessary CSS, and purpose of this project is not writing CSS, but making a webpage dynamic. After that, we create config folder where we place db.php and constants.php files which we use to connect our project with the database that we created. Lastly, we create controllers folder in the root directory, and create authController.php and userController.php files which are used to save and fetch data from the database. We extract that logic into their separate files so project is easier to manage and be scalable.

Throughout the project, we implemented form validation, both client-side and server-side. On top of that, we implemented protected route which we are unable to visit unless we are logged in. Passwords saved in the database are hashed, so if someone gets unauthorized access to our database, they will not be able to see passwords of our users. Code and comments about these features can be found in source folder.

To run the project, visit README file.

## Methodology
### Tools used for development
To develop this website we used HTML and CSS, which are the fundamental tools for building websites. On top of that, we used [PHP](https://www.php.net/) and [MySQL](https://www.mysql.com/) in order to make this website dynamic. [XAMPP](https://www.apachefriends.org/index.html) is used as an apache server which allows local machine to run PHP.
As an IDE (Integrated Development Environment), I used [Visual Studio Code](https://code.visualstudio.com/) which helps write HTML and CSS faster as it has auto-completion built in. 
PHP is programming language created in 1994, and it is mostly used in Web Development. MySQL is a database management system for SQL databases.
### System Requirements 
XAMPP, Web Browser
### Environmental Requirements
Operating System: Windows, Mac or Linux
### Data used

### Purpose of the development
Purpose for developing this project is getting familiar with development of a dynamic website using PHP and MySQL.

## Results
Fully functional registration/login system using PHP and MySQL. Some of the features include form validation, authentication, protected routes, etc.
![Register Page](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%232/Documentation/register.png)
![Login Page](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%232/Documentation/login.png)
![Home Page 1](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%232/Documentation/home_01.png)
![Home Page 2](https://github.com/atrujic/Internet-Programming/blob/master/Assignment%232/Documentation/home_2.png)
## Conclusion
In this project we made a simple website about Lionel Messi, using HTML and CSS. We described what each tag used on the website is used for and how to style it using CSS.

## Future Work 
Future work can include adding more content to the website, adding new tags and even including JavaScript to make the website dynamic.

## References 
HTML. Retrieved September 20, 2020, from https://www.w3schools.com/ <br />
Lionel Messi. (2020, September 18). Retrieved September 21, 2020, from https://en.wikipedia.org/wiki/Lionel_Messi