This page will tell you how to set up MySQL for Textventure.

---
 1. Install MySQL itself. Any edition may be used.
 2. Create a user with a password for MySQL.
 3. Create two databases. One can be named anything you want, the other must be named `textventure`. Allow the user you created to access both.
 4. In the `textventure` database, create a table named `rooms` and a table named `items`. `rooms` should be created like this:
```
CREATE TABLE rooms (  
    name  VARCHAR(48) NOT NULL,
    desc  TINYTEXT    NOT NULL, # Description  
    items TEXT        NOT NULL  # JSON         
);
```  
Make `items` look like this:
```
CREATE TABLE items (  
    name        VARCHAR(48) NOT NULL,  
    effect      TINYTEXT    NOT NULL, # Read Note 1 below
    uses        TINYINT     NOT NULL, # BOOL is the same as TINYINT
    description TINYTEXT    NOT NULL,
    movable     BOOL        NOT NULL,
    can_hold    BOOL        NOT NULL
);
```
    