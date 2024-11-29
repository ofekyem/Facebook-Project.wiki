# Run the Node JS server

## About the Node JS server

Welcome to the Facebook server, this server is made for our React and Android Facebook apps that we developed during the course
Advanced Programming in BIU. This is a Node JS server so in order to run and use it you need some development environment that supports it. We recommend to you use VS-CODE for this server. In order to make this server work, you will also need the software MongoDBCompass that you can install from the web. After this server is running you can use it in React/Android app by reading and cloning their pages.

(You can also use our react app without cloning the React repository and follow its page!, you can only run this server and then enter to the web using the port of the server http://localhost:8080/ , you can also change the port to whatever do you want in config -> .env.local)

In part 3 of the project we built this server and connected it to the website and android app we did in part 2 of the project.
In part4 of the project we were requested to connect our server into the TCP server that runs the Bloom filter of invalid URLs.

This server also contains an env file that is in charge of the size of the Bloom filter, the number of hash functions that are working on it, and the invalid URLs that will enter to it.
So overall, in order to make sure everything works well together you must also run the TCP server, so make sure you already read page 1 first!!! 

We suggest you to also read the ReadMe file of the folder "Node JS Server" that is in this repository. 

## Before running 
So, now that your TCP server is running from page 1 and you have MongoDbCompass, 

Lets open the folder "Node JS Server" that is in the repository on Vs-Code software.  

If you want to decide what will be the size , hash functions and URLs of the bloom filter, do this: 

*open the env file that is in this folder, this is what you will see there: 

![ENV](https://github.com/ofekyem/Facebook-Project/assets/118690276/9aef63c7-2962-4374-85e4-26a43d8c6cc9)

You have some URLs that will be inserted into the bloom filter (in CONNECTION_URL), and you also have its size and number of hash functions that are working on the insertion(in INITIALIZATION). 

If you want to add some URLs change the env file in CONNECTION_URL, Each URL need to be by our Regex that means: this regular expression will match any string that starts with "http" or "https", followed by "://", followed by one or more non-whitespace characters. (look at those 6 examples that you already have there. Also notice that each URL is separated by ',').  

You also need to make the TCP server work on your computer you need to put the IP of your computer that the TCP server is running on,
(if you use a VMWare virtual machine, you need to take its IP).

You need to change the address to your address in the ENV.local( where it is bolded in the pic up there).

After you have done that, make sure your TCP server is already running and continue. 

Also, you can find your IP in Linux running the command ifconfig

![ipconfig](https://github.com/ofekyem/Facebook-Project/assets/118690276/500636ec-b0a5-4be4-9cd8-62c9b86072c9)

You can also see there in the env file the section "PORT_BLOOM=5555" this is the TCP server port.


## Run The Server

After you did the last section, you already set things to connect to the TCP. 

Now you will also need to set up MongoDBCompass to work with this server, 
Open MongoDBCompass and start by clicking connect when you have this url in the box: 

![1](https://github.com/ofekyem/Facebook-Project/assets/118690276/1dca3c97-8aa6-4fb5-9704-1fe1f0a5cf66)

After that, add a database named "DB" and add for it 3 collections: "users", "posts", "comments". It should look like this: 

![2](https://github.com/ofekyem/Facebook-Project/assets/118690276/ee7afd8e-7e94-482f-8a62-088547f2d945)

After you have done that, go into the folder "Node JS Server" and run in your terminal (Or in Vs-Code terminal) the command: 
```
npm install 
```
And after it finished, you can run the server with the command: 
```
node app.js 
```
Right now your server is running and you can use it for React and Android apps.

Make sure you don't close the terminal of the running Node JS!!, because it will close the server!

(Also remember to not close the running of the TCP server from the last page)

# What's Next?  
So you already run TCP and Node JS, now you can choose which app you want to run:

Go to Page 3 for the Facebook Website. 

Go to Page 4 for the Facebook Android App.
