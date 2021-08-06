# Architecture 

<p align="center">
    <img style="margin: 0 0 0 60px" src="https://user-images.githubusercontent.com/42486737/126069966-34197ca1-d374-40b6-8569-f753432adb4a.png" alt="formica banner"/>
</p>


## Nginx  
Nginx acts as a proxy and exposes all the containers to a single endpoint which is port 80. Using Nginx gives us the freedom to extend current functionality to include HTTPS, Load Balancing etc. 

## React 
The React container is responsible for the frontend of our application. Currently, We are upstreaming Nginx proxy instead of having Nginx serve the production build of React which is much more optimized. We will be creating separate developer environment and production environment using different docker-compose. 

## Django 
Django is responsible for the backend of our web application and the python discord bot. It acts as a bridge between the frontend and the database while also providing other functionality such as Discord Auth, Token Authentication, Authorization etc. 

## Discord Bot 
The Discord bot has been written in Python and performs a number of actions to capture requests from user and interacting with backend. However there are set specific permissions to be used by the bot which will be explained in a page dedicated to the discord bot. 

## MySQL 
This is the database of our entire application, We will update this section with the schema being used by our application. 