use express, this is how you install express.
install express: npm i -S express....npm i -S whatever you want to install
npm start //starts the server
nodemon //relaunches the server every-time you make changes to file.
cors tells the browser this is an okay server to use
make env file: .env inside the env you write 

If you dont have json package do this first: npm init -y (initialize a package JSON for me).

//express is the library that lets us setup a server
const express = require('express');
npm i -S express in terminal

const app = express(); //this initialized our express server
const PORT = process.env.PORT ||3000;
require ('dotenv').config();

npm i -S dotenv in terminal 
app.use(cors()); //tells the browser that its okay to communicate with the domain

const cors = require('cors');




require('dotenv').config(); //dotenv is the library that lets us talk to our .env file

app.get('/pizza',(request, response) =>{    //routes
response.send('I like pizza');
}

app.use('*',(request, response) =>{
response.status(404).send('huh?');
})



notes =>
To turn on express sever: you need a port. const PORT = process.env.PORT || 3000;
app.listen(PORT, ()=> console.log (`listening on ${PORT}`));  //this starts our express server