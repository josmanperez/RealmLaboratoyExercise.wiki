The aim of this project is to teach some basic concepts of Realm with exercises to do in a guided way. 

This lab is created with docker so that it is independent of the environment where we want to do it. In addition, the necessary libraries will be installed only inside the container itself. 

It is composed of: 
1. A front end made in HTML with Javascript, [Ajax](https://api.jquery.com/jquery.ajax/) and [Socket.io](https://socket.io/) to manage the calls to the backend project and bootstrap to layout the styles.
2. A NodeJS application with the Realm library that will perform: 
    1. User authentication.
    2. Use of private partitions.
    3. CRUD operations.
    4. Monitoring changes to collections 

In this last part, we are going to perform a series of exercises that will help us to understand how to use Realm Sync in a real application. 
