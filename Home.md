#*Welcome to the Connected_House wiki!*

***

#Plan of the Wiki:

1. [General use](https://github.com/Thomas-dot-G/Connected_House/wiki#1--general-use)
2. [How to use the project quickly](https://github.com/Thomas-dot-G/Connected_House/wiki#2--how-to-use-the-project-quickly)
3. [How to create your own material](https://github.com/Thomas-dot-G/Connected_House/wiki#3--how-to-create-your-own-material)
4. [How to develop your own server] (https://github.com/Thomas-dot-G/Connected_House/wiki#4--how-to-develop-your-own-server)
5. [How to upload the first code](https://github.com/Thomas-dot-G/Connected_House/wiki#5--how-to-upload-the-first-code)
6. [Project detail information](https://github.com/Thomas-dot-G/Connected_House/wiki#6--project-detail-information)

#1- General use

#2- How to use the project quickly

#3- How to create your own material

##Connecting the bridge to the Internet:

To connect your bridge to the network, you will need a WIZ812MJ module (which is the ethernet port) to connect as it follows : 

![Table to connect the module to the bridge](https://github.com/Thomas-dot-G/Connected_House/blob/master/Pictures/Module-ethernet--moteino.PNG)
![Connectivity of the WIZ812MJ module](https://github.com/Thomas-dot-G/Connected_House/blob/master/Pictures/WIZ812MJ-connectivity.gif)

Once this is done, the moteino bridge will automatically recieved an IP address through the DHCP protocol.

#4- How to develop your own server
(thingspeak)
The server is easy to install on a virtual machine via virtuabox or vmware. You can use a version of Linux like Rasbian if you use a Raspery pi or the last stable version of Ubuntu. To communicate with the server it is then possible to use ssh. 
First downland the last version of the thingspeak server. 
During the download you can also install the required librairies: 
### Install Git and MySQL
`$ sudo apt-get update

$ sudo apt-get -y install build-essential git mysql-server mysql-client libmysqlclient-dev libxml2-dev libxslt-dev libssl-dev libsqlite3-dev

### Install Ruby on Rails and RubyGems

Useful link : https://rvm.io/rvm/install


try downloading the signatures:

    gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3

or if it fails:

    command curl -sSL https://rvm.io/mpapis.asc | gpg --import -


$ curl -sSL https://get.rvm.io | bash -s stable --ruby #install RVM

$ source ~/.rvm/scripts/rvm #NOTE: you might also have to start a new shell session

$ rvm get stable #update RVM to stable

$ rvm install 2.1.0 #install Ruby 2.1.0

$ rvm use 2.1.0 #use Ruby 2.1.0

$ rvm rubygems latest #install Gems

$ gem install rails #install Rails`

###Install thingspeak: 
Using the last version of the server that you'd just downloaded, you can now unzip it in the place of you choice and run the following command on a terminal : 
`$ cd path_to_thingspeak/thingspeak

$ gedit config/database.yml #modify the file with your own settings for your development and production databases

$ gem install bundler

$ bundle install #this operation can take a very long time (arount 2 hours) especially for the downloading of the file git://github.com/gregbell/active_admin.git

$ rake db:create

$ rake db:schema:load

$ rails server #launch Thingspeak web server in current session`

Then you can access to Thingspeak web interface at http://<VM IP> :3000/ (or http://localhost:3000/
from the VM itself). 

If you ever need to import an sql file filename.sql, just copy it in your thingspeak dirrectory and run the command : 

`$ mysql -u root -p thingspeak_development < filename.sql`


###Install Django

first, you need to install python.

install using the following commands:

> $ sudo apt-get install python-pip

then you can install the django package

> $ sudo pip install django

Now just download the Django folder from the repository put it wherever you want.
use the following command

> $ cd your_path_to_the_django_folder #NOTE: you need to be in the folder where there is the manage.py file

first create an admin :

> $ python manage.py createsuperuser

then juste type your superuser name and password.

you only need to run the server now

> $ python manage.py runserver

it should be available on http://172.0.0.1:8000 + you can access at the admin page with http://172.0.0.1:8000/admin


#5- How to upload the first code

##Uploading the code to the Bridge Moteino:

Get the Bridge code in the Bridge folder in this GitHub and with the Arduino App, upload the code in the Bridge Moteino. Then, connect it to the Ethernet.
If you are creating your own server, you will need a python script to be able to update wirelessly your code.

You can watch how to do it [here](http://lowpowerlab.com/moteino/#wirelessprogramming)

You can also check our more detail page [here](https://github.com/Thomas-dot-G/Connected_House/wiki/Wireless-Programming)

#6- Project detail information

##Identification:

The identification of a component id composed of:
The ID NETWORK, the GATEWAY, the NODEID, the TYPE and the VERSION, as followed:
*ID-NETWORKID-GATEWAY-NODEID-TYPE-VERSION*.

The Network is a number linking the bridge component and its probes.

## Communication Protocol

The database knows the version used for every probes. If a version is obsolete, the web software can send the new version to the moteino automatically.
The new code and the identification number of the probes to update are sent to the Bridge Moteino (the one connected to internet).
To update the software of the probes, one communication protocol has been adopted between the Bridge Moteino and the Probes ones:

The Bridge Moteino send an invitation to update the software as a broadcast with the identification number of the Probes Moteino to update. 

Once a moteino got the invitation with its identification number, it send back its identification number with a key word (“Yes” for example).

Once the Bridge Moteino got an answer, it wait a very short time and then send the new code.

The Probes Moteino update their code if they have been targeted and then send an answer to the Bridge Moteino with their new Identification number (that contains the version).
The Bridge Moteino the new identification update to the database and retry to send invitation later if some probes have not updated their code.