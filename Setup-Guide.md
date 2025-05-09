## To build and run this PHP + MongoDB CRUD API project, the following steps were completed on a Windows system:

### **PHP Installation(Windows)**
* PHP was downloaded from https://windows.php.net/download.
* The latest Thread Safe version for PHP 8.x was selected and extracted to C:\php.

The extracted directory was added to the system PATH:

* Open Start Menu → Edit the system environment variables → Environment Variables → System Variables → Path → Edit → New → Add: C:\php

To verify installation, the command php -v was executed in Command Prompt.

***

### **Composer Installation**
* Composer Setup was downloaded from https://getcomposer.org/Composer-Setup.exe.
* During installation, the path to php.exe was set to C:\php\php.exe.

Verification was done using: composer -V.

***

### **MongoDB Server Installation**
* MongoDB Community Server MSI was downloaded from https://www.mongodb.com/try/download/community.
* Default installation settings were used (including installing as a service).

Verification of MongoDB was performed by running: mongosh.

***

### **MongoDB PHP Driver Installation**
PHP version and architecture were identified with the following commands:

* `php -i | findstr "PHP Version"`
* `php -i | findstr "Architecture"`

The matching DLL file for the MongoDB PHP driver was downloaded from https://pecl.php.net/package/mongodb.

**Example:** php_mongodb-1.15.0-8.2-ts-vs16-x64.zip

Installation involved:
* Extracting the archive.
* Copying php_mongodb.dll to C:\php\ext\.
* Editing C:\php\php.ini to include: extension=mongodb

To verify the extension:
* Command Prompt was restarted.
* php -m | findstr mongodb was run to confirm the extension was active.

***

### **MongoDB PHP Library via Composer**
In the root of the project directory, the following command was run:

`composer require mongodb/mongodb`

This installed the official MongoDB library, completing the environment setup.
