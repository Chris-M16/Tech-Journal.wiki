# Main Build

### **Initial PHP-Apache Setup**
  1. Create a directory to store this project in. (I created a directory called project in my root directory).
  2. Create your docker-compose.yml file in this directory. 
  3. I first started by setting up a PHP Apache container. This looked like the below (ignore the bullet points):
      * version: '3.8'
      * services:
        * php-apache-environment:
          * container_name: php-apache
          * image: php:8.0-apache
          * volumes:
            * \- ./php/src:/var/www/html
          * ports:
            * \- 8000:80
  4. After this you should be able to access the webpage either via localhost or device on the network using port 8000. (localhost:8000, or docker01-chris:8000). This will display a forbidden message as there is nothing set up and no permissions are set.
  5. After I confirmed that this worked I created some more structure to my project directory. I started by creating a directory called src, which is used later on, and inside here I created another directory called php (structure should be ./project/src/php).
  6. Inside the php directory I created the index.php file. This is where we will be able to display information on our webpage using port 8000. Inside here I wrote a simple php script that would echo a message. To start the php script use '<?php' and then to end the php script use '?>'.
  7. After writing this file I went back to my project directory and ran 'sudo docker-compose up'. I then went to the webpage and refreshed and here I saw the message displayed.


###  **MySQL Database Setup**

  1. First we have to go to the src directory and create a file called 'DockerFile'. Here we will put the below:
      * FROM php:8.0-apache
      * RUN docker-php-ext-install mysqli && docker-php-ext-enable mysqli
      * RUN apt-get update && apt-get upgrade -y
  
  2. Change the docker-compose.yml file by modifying php-apache and adding a new service below the previous php-apache. It should now look like this: 
      * version: '3.8'
      * services:
        * php-apache-environment:
          * container_name: php-apache
          * build:
            * context: ./php
            * dockerfile: DockerFile
          * depends_on:
            * \- db
          * volumes:
            * \- ./php/src:/var/www/html
          * ports:
            * \- 8000:80
        * db:
          * container_name: db
          * image: mysql
          * restart: always
          * environment:
            * MYSQL_ROOT_PASSWORD: MYSQL_ROOT_PASSWORD
            * MYSQL_DATABASE: MY_DATABASE
            * MYSQL_USER: MYSQL_USER
            * MYSQL_PASSWORD: MYSQL_PASSWORD
          * ports:
            * \- "9906:3306"
  3. If you were to run this you should now see both containers up and running.
  4. To set up SQL with the PHP script we have to declare some variables. In the below script I do this and I also check the connection to MySQL:
      * $host = 'db'
      * $user = 'MYSQL_USER'
      * $pass = 'MYSQL_PASSWORD';
      * $conn = new mysqli($host, $user, $pass);
      * if ($conn->connect_error) {
        * die("Connection Failed: " . $conn->connect_error);
      * } else {
        * echo "Connected to MySQL server successfully!";
      * }
  5. After this if you run docker-compose and go to the website using port 8000 you will see that it displays a MySQL message.


###  **PHPMyAdmin Setup**

  1. Inside our docker-compose.yml file at the bottom of everything else we will add a new service. It looks like this:
      * phpmyadmin:
        * image: phpmyadmin/phpmyadmin
        * ports:
          * \- '8080:80'
        * restart: always
        * environment:
          * PMA_HOST: db
        * depends_on:
          * \- db
  2. After this we can access PHPMyAdmin via a web browser using port 8080. (localhost:8080). There should be a login screen and the username to get in is root and the password in our case is MYSQL_ROOT_PASSWORD.
  3. From this page we can run a SQL to setup a database for us. Go to the database we created (MYSQL_DATABASE) that is on the left side of the screen. In here at the top click SQL. Enter the below in here and then hit go:
      * drop table if exists `users`:
      * create table `users` (
        * id int not null auto_increment,
        * username text not null,
        * password text not null,
        * primary key (id)
      * );
      * insert into `users` (username, password) values
        * ("username1", "password1"),
        * ("username2", "password2"),
        * ("username3", "password3");
  4. After this there should be a table section under MYSQL_DATABASE on the left and in here you should be able to see this information.
  5. To make this accessible via the apache page we need to modify our php script.
  6. To do so we will change the script to look like the below:
      * $host = 'db'
      * $user = 'MYSQL_USER'
      * $pass = 'MYSQL_PASSWORD'
      * $mydatabase = 'MYSQL_DATABASE';
      * $conn = new mysqli($host, $user, $pass, $mydatabase);
      * if ($result = $conn->query($sql)) {
        * while($data = $result->fetch_object()) {
          * $users[] = $data;
        * }
      * }
      * foreach ($users as $user) {
        * echo "<br>";
        * echo $user->username . " " . $user->password;
        * echo "<br>";
      * }
  7. After this if you go to your webpage with port 8000 you will see all the information you input into that table in your database displayed in, 'username password' format.

# Dockercraft

  1. This was a little fun piece to add to the project. It is docker container however I did not have to do much work.
  2. First in your project directory enter, 'docker pull gaetan/dockercraft'
  3. Then to run it enter, 'docker run -t -i -d -p 25565:25565 -v /var/run/docker.sock:/var/run/docker.sock --name dockercraft gaetan/dockercraft'
  4. After this you can access all your docker containers via Minecraft.
  5. To do so download Minecraft and go to multiplayer. In here add a server or direct connect to your IP address:25565. You should load into your world and see a bunch of cubes that are labeled with signs. Inside each cube, you can start and stop each container and you can also remove containers. This is the extent of the physical aspects you can do. However, you can also enter docker commands in chat using '/docker'. 

## Project Files
  *  [Main Directory](https://github.com/Chris-M16/Tech-Journal/tree/master/SYS265/dockerProject/project)
  *  [docker-compose.yml](https://github.com/Chris-M16/Tech-Journal/blob/master/SYS265/dockerProject/project/docker-compose.yml)
  *  [DockerFile](https://github.com/Chris-M16/Tech-Journal/blob/master/SYS265/dockerProject/project/php/DockerFile)
  *  [index.php](https://github.com/Chris-M16/Tech-Journal/blob/master/SYS265/dockerProject/project/php/src/index.php)
## Sources

  *  https://github.com/docker/dockercraft
  *  https://betterprogramming.pub/setting-up-mysql-database-in-a-docker-d6c69a3e9afe
  *  https://adamtheautomator.com/apache-docker/
  *  https://www.section.io/engineering-education/dockerized-php-apache-and-mysql-container-development-environment/
  *  https://www.cloudreach.com/en/technical-blog/containerize-this-how-to-use-php-apache-mysql-within-docker-containers/
