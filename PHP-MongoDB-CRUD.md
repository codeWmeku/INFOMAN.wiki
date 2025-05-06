📦 What You’ll Be Installing
PHP

Composer (PHP package manager)

MongoDB (database)

MongoDB PHP driver

A simple PHP app to create, read, update, and delete data

✅ Step 1: Install PHP
Skip this if PHP is already installed.

Go to: https://windows.php.net/download/

Download a Thread Safe PHP 8.x (x64) version (under VS16 x64).

Extract the ZIP file to: C:\php

Add PHP to your system PATH:

Start Menu → search “Environment Variables” → Open

Click “Environment Variables” → In System Variables, find Path → Click “Edit”

Add this line: C:\php

Open Command Prompt and check:

nginx
Copy
Edit
php -v
✅ You should see your PHP version.

✅ Step 2: Install Composer (PHP Package Manager)
Download: https://getcomposer.org/Composer-Setup.exe

During install, it will ask for PHP path — point it to:

makefile
Copy
Edit
C:\php\php.exe
After installing, check it works:

nginx
Copy
Edit
composer -V
✅ You should see the Composer version.

✅ Step 3: Install MongoDB Server
Download MongoDB: https://www.mongodb.com/try/download/community

Choose latest Windows MSI version

Run the installer → keep default options → install as a service

To test MongoDB is running, open Command Prompt and type:

nginx
Copy
Edit
mongosh
✅ You should see a MongoDB shell.

✅ Step 4: Install MongoDB PHP Driver
First, check your PHP version and system type:

nginx
Copy
Edit
php -i | findstr "PHP Version"
php -i | findstr "Architecture"
Example output: PHP Version => 8.2.6, Architecture => x64

Go to: https://pecl.php.net/package/mongodb

Download the DLL that matches your PHP version and architecture.
Example: php_mongodb-1.15.0-8.2-ts-vs16-x64.zip

Extract the ZIP

Copy php_mongodb.dll to:

makefile
Copy
Edit
C:\php\ext\
Open C:\php\php.ini and add this line at the bottom:

ini
Copy
Edit
extension=mongodb
Restart Command Prompt and type:

nginx
Copy
Edit
php -m | findstr mongodb
✅ You should see "mongodb" listed.

✅ Step 5: Install MongoDB PHP Library
Inside your project folder (where your PHP files will be), run:

bash
Copy
Edit
composer require mongodb/mongodb
This installs the official MongoDB library for PHP.

🎯 Your System is Ready!
🧩 File Structure (Example)
pgsql
Copy
Edit
/php-mongo-crud
├── vendor/         # Composer files
├── config.php      # MongoDB connection
├── create.php      # Create record
├── read.php        # Read records
├── update.php      # Update record
├── delete.php      # Delete record
├── composer.json   # Dependencies
🧪 Testing the API with Postman
Now you can test your PHP API with Postman:

POST to http://localhost/php-mongo-crud/create.php

GET from http://localhost/php-mongo-crud/read.php

PUT to http://localhost/php-mongo-crud/update.php

DELETE to http://localhost/php-mongo-crud/delete.php

✅ Make sure to send JSON data in the request body for POST, PUT, DELETE.