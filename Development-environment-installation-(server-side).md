For Ubuntu 11.4 

**Dependencies**

* python >= 2.6
* django >= 1.2
* couchdb >= 0.11.0
* coucdbkit >= 0.4.8
* tornado >= 2.0.0
* markdown >= 2.0.0
* pytz
* PIL >= 1.1.6
* lettuce >= 0.1.9 (tests)
* lxml >= 2.2.0 (tests)

**Installation**

1) Install following packages :

    python python-setuptools python-pip python-pycurl python-daemon python-imaging couchdb git

Via easy_install install Couchdbkit, Django, Tornado, Markdown, Lettuce and Lxml :

    pip install couchdbkit django tornado markdown lettuce lxml pytz

2) Get Newebe project from Github :

    git clone git://github.com/gelnior/newebe.git

3) In Newebe directory lauch following command to build tables inside DB:

    python syncdb.py
 
4) Update settings.py if you need to change port and DB name. For that change the constants : *TORNADO_PORT* et *COUCHDB_DB_NAME*. Default port is 8000 and default DB is *newebe*.
The last constant to set is *TIMEZONE*, it is mandatory to have correctly displayed times. Here is the list of available timezones.

5) Set *DEBUG* constant as *True* in *settings.py*.

6) Run server:

    python newebe_server.py

