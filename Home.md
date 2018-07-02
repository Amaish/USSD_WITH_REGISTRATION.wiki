# Welcome to the USSD_WITH_REGISTRATION wiki!
## Step 1:
### ussd.sql
Start by creating the DB, this is essential for the management of levels as well as registration. In this case, the host has been set as localhost since the DB is hosted locally. You can choose a name of your own choice, in this example the database name is `ussd`. The DB has two tables `session_levels` and `users`, the `session_levels` is used to manage the levels while the `users` table is used to store the user registration information.  
The `session_levels` table has the following columns:

    `sessionId` varchar(50) NOT NULL,
    `phonenumber` varchar(30) NOT NULL,
    `level` tinyint(1) NOT NULL,
    `hops` int(2) NOT NULL 
The `users` table has the following columns:

    `id` int(5) NOT NULL,
    `name` varchar(30) NOT NULL,
    `phonenumber` varchar(30) NOT NULL,
    `reg_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
Alternatively you can import ussd.sql to get the database above.
### dbConnector.php
With the above database, a dbDConnector can now be created, for the connection credentials use your appropriate credentials. In this example the following credentials were used:  
    `$servername = 'localhost';`  
    `$username = 'root';`  
    `$password = "";`  
    `$database = "ussd";`  
The next step in dbConnection is to create the connection after which the connection is checked for errors, if you wish to you can log the errors in a file or db.
### functions.php

