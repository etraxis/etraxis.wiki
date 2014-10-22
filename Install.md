## Step 1. Deploy

eTraxis sources are located in the "src" directory of "etraxis" package. Just copy the content of this directory to location where the application will be hosted. Don't copy the directory itself — copy its contents only. Also you don't need to copy any other directories of the package — other directories are required at once (like "tools", which is needed for initial installation, or for upgrade from older version), or are not required at all and added to the package for informative purpose (e.g. like "docs").

## Step 2. Create Database

#### MySQL

You have to create initial data schema by executing "/tools/sql/mysql50.sql" script. This script will create database named "etraxis" and all required tables. If you would like to have database with another name, please change following lines accordingly:

```sql
create database etraxis;
use etraxis;
```

Also this script will create one predefined user with "root" login, empty password and administrator permissions. You may use this account for first log in eTraxis. Please do not forget to set its password!

#### Microsoft SQL Server

You have to create initial data schema by executing "/tools/sql/mssql2k.sql" script. This script will create database named "etraxis" and all required tables. If you would like to have database with another name, please change following lines accordingly:

```sql
create database etraxis;
use etraxis;
```

Also this script will create one predefined user with "root" login, empty password and administrator permissions. You may use this account for first log in eTraxis. Please do not forget to set its password!

#### Oracle

You have to create initial data schema by executing "/tools/sql/ora9i.sql" script. Before executing the script you have to create new Oracle user that will be used to work with database. The script will connect to database as this user and create all required tables. Please set valid username, password and database in the following line before executing the script:

```sql
connect etraxis/password@database;
```

Also this script will create one predefined user with "root" login, empty password and administrator permissions. You may use this account for first log in eTraxis. Please do not forget to set its password!

#### PostgreSQL

At first you have to create new database by executing the following SQL command (if you would like to have database with another name, please change the command accordingly):

```sql
create database etraxis with encoding 'unicode'
```

The important thing here is to use UNICODE as encoding of the database. When database is created, you have to create initial data schema by executing "/tools/sql/pgsql80.sql" script, which will create all required tables. Also this script will create one predefined user with "root" login, empty password and administrator permissions. You may use this account for first log in eTraxis. Please do not forget to set its password!

## Step 3. Configure PHP

#### Required PHP extensions

You need at least following extensions:

* [iconv](http://www.php.net/manual/iconv.setup)
* [mbstring](http://www.php.net/manual/mbstring.setup)
* [xsl](http://www.php.net/manual/xsl.setup)

If you are going to use **LDAP** for authentication, you need also "[ldap](http://www.php.net/manual/ldap.setup)" extension.

If you will use **MySQL** as your database server, you need "[mysql](http://www.php.net/manual/mysql.setup)" extension in addition.

If you will use **Microsoft SQL Server** as your database server, you need "[sqlsrv](#user-content-additional-information-for-microsoft-sql-server-users)" extension (v1.1 or later).

If you will use **Oracle** as your database server, you also need "[dbx](http://www.php.net/manual/dbx.setup)" and "[oci8](http://www.php.net/manual/oci8.setup)" extensions.

If you will use **PostgreSQL** as your database server, you need "[pgsql](http://www.php.net/manual/pgsql.setup)" extension.

#### Additional information for Microsoft SQL Server users

If you use Microsoft SQL Server as a database server, you also have to install to your web server the following items:

1. [SQL Server Driver for PHP](http://sqlsrvphp.codeplex.com/), which version must be v1.1 at least. You can download it either from Microsoft, or from [here](https://raw.githubusercontent.com/wiki/etraxis/etraxis-obsolete/bin/SQLServerDriverForPHP11.EXE) (v1.1, 703.9 KB), [here](https://raw.githubusercontent.com/wiki/etraxis/etraxis-obsolete/bin/SQLSRV20.EXE) (v2.0, 789.4 KB), or [here](https://raw.githubusercontent.com/wiki/etraxis/etraxis-obsolete/bin/SQLSRV30.EXE) (v3.0, 658.8 KB).
1. [Microsoft SQL Server 2008 Native Client](http://www.microsoft.com/sqlserver/2008/en/us/native-data-access.aspx). You can download it either from Microsoft, or from [here](https://raw.githubusercontent.com/wiki/etraxis/etraxis-obsolete/bin/sqlncli.msi) (4.4 MB).

## Step 4. Configure eTraxis

Before start to use eTraxis you have to configure it via "/src/config.php" configuration file. Below is description of its mandatory options. The rest of eTraxis configuration options are described in "[Configuration](Configuration)" section.

#### WEBROOT

Web path where eTraxis is accessible. The path *must* be finished with "/" character. It could be something like "http://www.domain.com/etraxis/".

#### DATABASE_DRIVER

Type of database connection. Possible values are:

```
1 — MySQL
2 — Microsoft SQL Server
3 — Oracle
4 — PostgreSQL
```

#### DATABASE_HOST

Address of database server. Both IP or DNS-name are fine.

#### DATABASE_DBNAME

Alias of database.

#### DATABASE_USERNAME / DATABASE_PASSWORD

Name and password of database user, which will be used to work with database. User *must* have rights to execute **SELECT**, **INSERT**, **UPDATE** and **DELETE** SQL-statements.

## Self diagnosis page

When you done with configuration, you can also check it via self diagnosis page — just replace "/records/index.php" in your URL with "/diag/index.php", and fix all displayed failures. The page will check whether you have all required PHP extensions installed and all sensitive options set to valid values.

If nothing did help, feel free to contact me at "[Feedback & Support](https://forum.etraxis.com/)" forum.