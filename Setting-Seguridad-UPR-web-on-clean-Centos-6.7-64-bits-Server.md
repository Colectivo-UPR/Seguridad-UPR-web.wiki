## OS requirements:

#### Install using yum (root user)
* httpd
* mysql-server
  * Configure Mysql root password: [reference](https://www.atlantic.net/community/howto/install-lamp-centos-6/#attachment_2654)
* mysql-devel
* python-devel
* python-setuptools
* gcc

`yum install httpd mysql-server mysql-devel python-setuptools python-devel gcc`                  

#### Install (root user) using easy_install

* virtualenv
* pip

`easy_install virtualenv pip`

***

### Set up Seguridad UPR web

The next commands where executed from the home directory of the user that would run the django backend project. 

#### Clone project from github

`git clone https://github.com/Colectivo-UPR/Seguridad-UPR-web.git`

#### Create the python virtual environment for the project python packages

`virtualenv venv`

##### Activate the virtual environment

`source venv/bin/activate`

##### Move to the project directory

`cd Seguridad-UPR-web/seguridad-upr/`

##### Install required python packages using pip

`pip install -r requirements.txt`

### Setup project database

