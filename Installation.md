###Dependencies###

* Python > 2.6
* Couchdb >= 0.11.0
* Coucdbkit >= 0.4.8
* Tornado >= 2.0.0
* Pycurl >= 1.0.0
* Daemon >= 1.0.0
* Markdown >= 2.0.0
* PIL >= 1.1.6
* pytz


###Easy way (only Debian/Ubuntu)###

Download and run installation script:

    wget https://raw.github.com/gelnior/newebe/master/deploy/install_deb.sh
    sh install_deb.sh

###Procedure###

**step 1** Install following packages (Git, Python & tools and CouchDB):

    apt-get install python python-setuptools python-pip python-pycurl python-daemon python-imaging couchdb git openssl

Via easy_install install couchdbkit, markdown and tornado:

    pip install couchdbkit tornado markdown pytz

**step 2** Get Newebe from Github or unpack the downloaded archive:

    git clone git://github.com/gelnior/newebe.git 

**step 3** Ensure database is started, then in Newebe directory execute following command to configure database :

    python syncdb.py

**step 4** Update deployment file (deploy/newebe) by changing NEWEBE_PATH and PIDFILE constants to make it point to your Newebe directory (pid file will be created at first startup).

**step 4 bis** To change database name or port change, you must modify your *settings.py* file by settings the following constants : TORNADO_PORT and COUCHDB_DB_NAME. Default port is 8000 and default database name is newebe. 
Time zone is set in the same you. So if you want to set your own time zone, you must change the TIMEZONE constant value by your timezone. Here is the list of [[available timezones]].

NB: The best way to deal with specific configuration is to set this variable in a filed called *local_settings.py* in the same directory as *settings.py*.

*local_settings.py* exemple:

    TORNADO_PORT = 8000
    COUCHDB_DB_NAME = "newebe"
    TIMEZONE = "Europe/Paris"
    DEBUG = False
    COOKIE_KEY = "61oETzKXQAGaYdkL5gEmGeJJFuYh7EQnp2XdTP1o/Vo="


**step 5** Copy file deploy/newebe in the folder /etc/init.d/ then give it execution rights.

    cp deploy/newebe /etc/init.d
    chmod +x /etc/init.d/newebe


**step 6** Create certificate for HTTPS and protect it. This will ask some questions, answer as you like:

    sudo openssl genrsa -out ./server.key 1024
    sudo openssl req -new -x509 -days 3650 -key ./server.key -out ./server.crt
    sudo chmod 640 server.key
    sudo chown root:ssl-cert server.key

**step 6 bis** Create your own secret cookie key with following command:

    < /dev/urandom tr -dc A-Za-z0-9_ | head -c50

and in *local_settings.py* put the result as string value of constant COOKIE_KEY

    COOKIE_KEY = "61oETzKXQAGaYdkL5gEmGeJJFuYh7EQnp2XdTP1o/Vo="

**step 7** Start Newebe server.

    /etc/init.d/newebe start

**step 7** Check that everything is fine via your web browser : go to the URL http://localhost:port/ (replace port by TORNADO_PORT value, default is 8000).

###Warning###

Newebe is in its early stage of development. For now, it is only a prototype without security features. Use it just for fun and don't expect reliability from it.
