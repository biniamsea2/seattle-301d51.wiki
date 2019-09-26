Methodoverride needs to be above the api routes.
how to have html update (do this with another library called method override) In dependencies => 
const methodoverride = require ('method-override);
install it npm i -S method-override

make a route to listen to the update
app.put('./update/:task_id', updateTask); create function updateTask saying what it needs to do

create a new form (did it in detail.ejs, inside of a section tag) for the method you make it a post.

if request body exist and if the typeof it is object and if '_method' is there then let method = request.body._method. Then delete request.body._method, then return method.

add, app.use(methodoverride (request, response) =>{ 
if (request.body && typeof request.body === 'object' && '_method' in request.body){
let method = request.body._method;
delete request.body._method;
return method;
}
})

make an input with a type = to hidden with a name= '_method' and a value='put'