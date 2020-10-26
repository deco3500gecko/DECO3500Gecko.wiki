Welcome to the classBuddy wiki!

Link to Promotional Material

Link to prototype and how to deploy it

# How to Deploy the Prototype

Our prototype uses CodeIgniter, a rapid web development framework for PHP. In order to deploy the prototype, 
1. You must install CodeIgniter (preferably CodeIgniter 3) from [https://codeigniter.com/download](https://codeigniter.com/download) and, because the project is running on a localhost server, you will also need to install XAMPP from [https://www.apachefriends.org/index.html](https://www.apachefriends.org/index.html).

![codeigniter](https://user-images.githubusercontent.com/45459833/97135452-091a7d00-179c-11eb-88ec-211314b8c9ff.JPG)
![xampp](https://user-images.githubusercontent.com/45459833/97135499-2fd8b380-179c-11eb-8561-210387e537c8.JPG)

2. Once installed, run XAMPP control panel and run Apache and MySQL.

![xamppPanel](https://user-images.githubusercontent.com/45459833/97135772-0d936580-179d-11eb-9e7c-848044a56e81.png)

3. Download this project's source code. Navigate to where XAMPP is installed - usually this is in your main drive. Then, navigate to 'htdocs' and create a folder named anything (this name will be used to access the prototype on the localhost server. Place the previously downloaded source code into this folder.

![htdocs](https://user-images.githubusercontent.com/45459833/97136024-b6da5b80-179d-11eb-9cec-009e7f45da6c.JPG)

4. In the source code there should be a file called 'deco3500.sql'. Keep this file in an easy to access place. Go to your browser and type localhost/phpmyadmin in the URL. There, import the sql file.

![phpmyadmin](https://user-images.githubusercontent.com/45459833/97136114-fa34ca00-179d-11eb-839a-3491090aab28.JPG)

5. To access and use the prototype, type localhost/name_of_your_folder in your browser URL.

![project](https://user-images.githubusercontent.com/45459833/97136229-497afa80-179e-11eb-8671-4cc89b383584.JPG)
