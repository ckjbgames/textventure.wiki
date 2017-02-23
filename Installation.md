This page will show you how to properly install Textventure on your machine.  
Before you install Textventure on your system, make sure you have the following:
 * Python 2.7 (tested with C implementation, available on the official Python website [here](https://www.python.org/downloads/)).
 * MySQL (any edition will do, as long as you are up to date)
 * MySQLdb library for Python (available [here](https://sourceforge.net/projects/mysql-python), also requires _mysql library)

---
##For Linux (and other UNIX) systems
 * Make sure you have the requirements listed earlier, along with the following:
     * An up-to-date version of bash
     * An up-to-date version of your operating system

---
 1. Download the tarball for the latest version of Textventure. Extract the archive into a directory named `textventure` in `/usr/games` (create this directory if it does not exist).
 2. Modify the file permissions on Textventure itself and the launcher so that all users can execute them, and change the permissions on the help files so that all users have read access on them.
 3. Set up your MySQL database as necessary, and modify launcher.sh to comply with your setup.
 4. In `/var/games` (once again, create it if it does not exist), create a directory named `textventure`, and, in this directory, create another named `saves`. Make sure you change the permissions so that anyone can read and write to files in `/var/games/textventure/saves`.
 5. If you didn't care to read those instructions and do it yourself, execute the following bash script as root:
```
if [ -d /usr/games ]; then
    cd /usr/games
    wget 'https://github.com/ckjbgames/textventure/archive/(current version).tar.gz'
    tar -xvzf (current_version).tar.gz
    cd textventure
    for x in ('bin/textventure' 'launcher/launcher.sh');do
        chmod 754 $x 
    done
fi
#WORK IN PROGRESS
```