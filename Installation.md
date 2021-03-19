1. Clone this repository to the root folder of your host
2. Install project dependencies with the following command
* **composer install**

3. Create Database
4. make a copy of .env.example (in root folder) &amp; rename it to .env
5. Create a new MySql database
6. Configure your database credentials in .env file
  * DB\_DATABASE=project\_documents\_repository
  * DB\_USERNAME=root
  * DB\_PASSWORD=

7. Configure your super admin credentials in .env file
  * SUPERADMIN\_NAME=&quot;Super Admin&quot;
  * SUPERADMIN\_EMAIL=admin@localhost.com
  * SUPERADMIN\_PASSWORD=password

8. Run DB migration with the following commands
  * **php artisan migrate**
  * **php artisan db:seed**

9. Generate app key with the following command
  * **php artisan key:generate**