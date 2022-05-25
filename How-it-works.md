This application is based on a front end that sends requests for the different functionalities implemented to a NodeJS backend with the realm library SDK through Ajax. 

The backend is a NodeJS application listening on port 3200.  This backend implements all the functionalities explained in this lab and has a listener that reacts to changes made to the contact collection. When a change is registered it communicates it to the frontend via sockets. 

The general diagram of the above is the following: 

![Full workflow](https://i.imgur.com/0VbR3mf.png)