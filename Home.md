Welcome to the GlobalKinetic wiki!

Below is an sql used for creating the table used by the GlobalKinetic project.

CREATE TABLE UserTable (UserID INTEGER PRIMARY KEY NOT NULL GENERATED ALWAYS AS IDENTITY (START WITH 1, INCREMENT BY 1), 
                        UserName VARCHAR(25) NOT NULL, 
                        Password VARCHAR(25) NOT NULL, Phone VARCHAR(25), IsAdmin BOOLEAN, LastLogIn Date)
