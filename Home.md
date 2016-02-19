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

To start, go to the URL in the top of this main repository to go to the connected house web site.
There you can sign up to create your account.

You need to get some Bridge and Probes (the administrator of the project are selling some).
Once you have that, you need to register them on the web site (Sensors -> new Sensor)
The name (or ID) given is the one that has been given with the probes (or bridge), it is unique. If you made your probes or buy it somewhere else, you need to put that an id in the non flashable memory of your moteinos and put the same when registering it.

You now have some register bridge and probes, you can create a channel. They are used to view your data.
Each channel can track some sensors. (Channels -> new Channel)

After that, when your probes are sending data, you can visualise them. To visualise them, you should go to Channels -> my Channels and click on watch to follow a set of sensors. The last channel you clicked on will be the one you visualise.

Now you can click on the menu to see you data according to the type of data you send


#2- How to use the project quickly

#3- How to create your own material

##Connecting the bridge to the Internet:

To connect your bridge to the network, you will need a WIZ812MJ module (which is the ethernet port) to connect as it follows : 

![Table to connect the module to the bridge](https://github.com/Thomas-dot-G/Connected_House/blob/master/Pictures/Module-ethernet--moteino.PNG)
![Connectivity of the WIZ812MJ module](https://github.com/Thomas-dot-G/Connected_House/blob/master/Pictures/WIZ812MJ-connectivity.gif)

Once this is done, the moteino bridge will automatically recieved an IP address through the DHCP protocol.

#4- How to develop your own server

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

Once a moteino got the invitation with its identification number, it reboot, and will eventually send some new data transmitted to the server. If so, the new ID of that moteino will contain the new version in it, and the server (that receive the ID) will know that the moteino has been updated. If the updat has fail, the previous ID will be send along the data, and next time the bridge will ask for update, it will send back the update.

The Probes Moteino update their code if they have been targeted and then send an answer to the Bridge Moteino with their new Identification number (that contains the version) when they send some data.
