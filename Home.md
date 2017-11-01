# Welcome to the Dumisani-sRetailBusiness wiki!
**Fonts,colors and images are completely up 2 you**

**Happy developing:-)**

# Task 1 Webserver for chrome
Setup webserver for chrome https://chrome.google.com/webstore/detail/web-server-for-chrome/ofhbbkphhbklhfoeikjpcbhemlocgigb?hl=en to host Dumisani-sRetailBusiness website.

# Task 2 Landing Page (basic CRUDE example)
### Landing page login/Register page
This is an example that shows the basics of how to create CRUD screens with NodeJS using ExpressJS and MySQL. CRUD stands for Create, Read, Update and Delete - this is the bread and butter of web application development.
You use CRUD to manage all the data in your web application. Once data is stored it can be retrieved, updated, deleted or whatever your demanding client wants.
I kept this example simple on purpose, but it can be used as the base of something much more complicated.
### Setup
To run this example locally you will need to have installed
* NodeJS 
* npm 
* MySql 
* A MySQL client - I recommend PHPMyAdmin 
You can use apt-get to install all of the above.
### Node JS
Open a terminal window to check if you need to install node & npm, by trying to run these two commands.
On Ubuntu to install node & npm use this commands:
sudo apt-get install nodejs-legacy 
sudo apt-get install npm 
### Install MySQL
Use these instructions to install MySQL & PHP on Ubuntu.
(https://www.digitalocean.com/community/tutorials/a-basic-mysql-tutorial)
### PhpMyAdmin
You need a tool to administer your database, we will use PhpMyAdmin for that. It's a web application that allows you to administer you database.
Use these instructions to install it:
(https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-14-04)
If you have trouble running phpmyadmin locally after the installation it is most likely due to the fact that you didn't select the install options for Apache. When given the option to install to Apache config for phpmyadmin you need to select it explicitly using the space bar. But all is not lost - reconfigure Apache and phpmyadmin by using this command sudo dpkg-reconfigure phpmyadmin on the command line. Be sure to select Apache this time around!

## Database setup
Once you have all the above installed you need to setup a database.
To setup the database open a SQL window in PhpMyAdmin and run this sql:

CREATE DATABASE my_merchandise;

CREATE USER green_grocer@localhost IDENTIFIED BY 'password';

GRANT ALL PRIVILEGES ON my_merchandise.* TO green_grocer@localhost;

FLUSH PRIVILEGES;

Once the database is created execute this SQL command in the database to create the merchandise table. Be sure to run this in the newly created my_merchandise database.

create table Merchandise (

        id int not null auto_increment,

        description char(100),

        primary key(id)

        );

Once done check if the table was create successfully. You can do that by running this sql command in the my_products database:
select * from merchandise

# Task 3 Home Page
Navigation bar with a drop down sidebar menu which contains categories of all Merchandise.

# Task 4 Topline menu
*  Topline menu should have a search bar 
*  Call-to-action button with camera to upload Merchandise.

# Task 5 Advertisements
Advert banners below the navigation and before footer.

# Task 6 Testimonials
Images of the Merchandise with a short description.

# Task 7 Geolocation
Map of the where to seller is located. 
