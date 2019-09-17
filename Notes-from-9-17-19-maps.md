Learned for in, which is another way to do a for loop.
Also learned a for of.
learned map notes on paper.
NOTES: code review => Creating the server:
If you dont have json package do this first: npm init -y (initialize a package JSON for me).
in the env file write PORT = 3000

const express = require('express');
require ('dotenv').config();
const cors = require('cors');    browser police(you are or aren't allowed to connect to the server)

const app = express();
app.use (express.static('public'));   serve any files from the public folder.

app.use(cors();     allows everyone to use our server.
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`listening on ${PORT}`));          this is what will turn it on.

**Make sure to insall all the stuff you need with**: npm i -S express 
npm i -S cors
npm i -S dotenv
Now you can turn on the server.

**Now build your routes:**

app.get('/escape',(request, response)=>{
const code = required








