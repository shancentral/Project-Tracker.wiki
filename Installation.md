1. Clone this repository to the root folder of your host
2. Install project dependencies with the following command
  1. **composer install**

1. Create Database
2. make a copy of .env.example (in root folder) &amp; rename it to .env
3. Create a new MySql database
4. Configure your database credentials in .env file
  1. DB\_DATABASE=project\_documents\_repository
  2. DB\_USERNAME=root
  3. DB\_PASSWORD=

1. Configure your super admin credentials in .env file
  1. SUPERADMIN\_NAME=&quot;Super Admin&quot;
  2. SUPERADMIN\_EMAIL=admin@localhost.com
  3. SUPERADMIN\_PASSWORD=password

1. Run DB migration with the following commands
  1. **php artisan migrate**
  2. **php artisan db:seed**

1. Generate app key with the following command
  1. **php artisan key:generate**