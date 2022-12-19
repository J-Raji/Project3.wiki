Welcome to the Project3 wiki!
# MERN STACK Implementation

## Update and Upgrade new Instance
`sudo apt update`
`sudo apt upgrade`
![Image of Update and Upgrade](upd-upg.PNG)

## NODE.JS install
`curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -`
![Image of NODE JS install ](nodejs.PNG)

## NODE.JS update
`sudo apt-get install -y nodejs`
![Image of Node JS update](nodjsup.PNG)

## Application of code-initial 
`mkdir Todo`
`ls`
`cd Todo`
`npm init`
-Click Enter and some other times
-Type Yes

![Image of application of code-npm initialization](initnpm.PNG)

## Express Js install
`npm install express`
![Image of express install](expressinst.PNG)

## create file index
`touch index.js`

## Install dotenv
`npm install dotenv`
![Image of dotenv](dotenv.PNG)

# Edit index file
`vim index.js`

>const express = require('express');
require('dotenv').config();

const app = express();

const port = process.env.PORT || 5000;

app.use((req, res, next) => {
res.header("Access-Control-Allow-Origin", "\*");
res.header("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept");
next();
});

app.use((req, res, next) => {
res.send('Welcome to Express');
});

app.listen(port, () => {
console.log(`Server running on port ${port}`)
});

### to save
-type :w ,ENTER
-and :qa ,ENTER to exit vim

## Check port in terminal
-Open Terminal
-`cd Todo`
-`node index.js`
![Image of view port in terminal](chkport-term.PNG)

## Add inbound rule for
-Custom TCP
-Port 5000
-Description "Port 5000 for Project MERN "To-do" application deployment"
![Image of view Port 5000 active](port5000.PNG)

## View in browse
[http://3.92.213.228:5000]
![Image of view express](viewexp.PNG)

## Routes
There are three actions that our To-Do application needs to be able to do:
1. Create a new task
2. Display list of all tasks
3. Delete a completed task

## Blocker unable to connect to instance
- Created another inbound rule for ssh port 80
- Set inbound for HTTP on port 80
-set for inbound for ssh on port 22
![Image of Failed to connect to instance on terminal](blockerinb.PNG)

## create route direction and set to it
`mkdir routes`
`cd routes`
`touch api.js`
![Image of mkdir and cd routes](mkdir-cdR.PNG)

## Insert into api.js
`vim api.js`
>const express = require ('express');
const router = express.Router();

router.get('/todos', (req, res, next) => {

});

router.post('/todos', (req, res, next) => {

});

router.delete('/todos/:id', (req, res, next) => {

})

module.exports = router;


** save with ** 
:w ENTER and
:qa ENTER

![Image of Insert in api.js](insertapi.PNG)

## Create Models Directory
`cd Todo`

## Install Mongoose
`npm install mongoose`
![Image of Mongoose installed](mongoose.PNG)

## Create Models Directory
`mkdir models`
`mkdir models && cd models && touch todo.js`
`vim todo.js`

## insert into todo.js
>const mongoose = require('mongoose');
const Schema = mongoose.Schema;

//create schema for todo
const TodoSchema = new Schema({
action: {
type: String,
required: [true, 'The todo text field is required']
}
})

//create model for todo
const Todo = mongoose.model('todo', TodoSchema);

module.exports = Todo;`

**save with**
:w ENTER 
:qa ENTER

## Change directory from Todo to Routes
` cd ..`
`cd routes`
`vim api.js
- Delete contents with :%d ENTER
-update with

>const express = require ('express');
const router = express.Router();
const Todo = require('../models/todo');

router.get('/todos', (req, res, next) => {

//this will return all the data, exposing only the id and action field to the client
Todo.find({}, 'action')
.then(data => res.json(data))
.catch(next)
});

router.post('/todos', (req, res, next) => {
if(req.body.action){
Todo.create(req.body)
.then(data => res.json(data))
.catch(next)
}else {
res.json({
error: "The input field is empty"
})
}
});

router.delete('/todos/:id', (req, res, next) => {
Todo.findOneAndDelete({"_id": req.params.id})
.then(data => res.json(data))
.catch(next)
})

module.exports = router;


![Image of Modified api.js file](mod-apijs.PNG)

## MOBAXTERM New session
- Download and Install MobaXterm Home edition
- New SSH session
- Copy IP address
- Username
- Specify Primary Key (pick from download folder)

![Image of MobaXterm session established](mobaXterm.PNG)

## Backend Configuration
`sudo apt update`
`sudo apt upgrade`
![Image of running apt update and upgrade in MobaXterm](mod-apt.PNG)

## Location of Node.JS
`curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -`

## checklist
- Sign in Mlab free account
- Create new cluster with network IP from anywhere
![Image of Cluster in atlas](atlas.PNG)

## Create a new file process.env in Todo directory
`cd Todo`
`touch process.env`
`vim process.env`
>DB = 'mongodb+srv://<username>:<password>@<network-address>/<dbname>?retryWrites=true&w=majority'

![Image of env](env.PNG)

### Modifying index.js file
`vim index.js`
- Type ESC, :%d Enter
-Insert with i
>const express = require('express');
const bodyParser = require('body-parser');
const mongoose = require('mongoose');
const routes = require('./routes/api');
const path = require('path');
require('dotenv').config();

const app = express();

const port = process.env.PORT || 5000;

//connect to the database
mongoose.connect(process.env.DB, { useNewUrlParser: true, useUnifiedTopology: true })
.then(() => console.log(`Database connected successfully`))
.catch(err => console.log(err));

//since mongoose promise is depreciated, we overide it with node's promise
mongoose.Promise = global.Promise;

app.use((req, res, next) => {
res.header("Access-Control-Allow-Origin", "\*");
res.header("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept");
next();
});

app.use(bodyParser.json());

app.use('/api', routes);

app.use((err, req, res, next) => {
console.log(err);
next();
});

app.listen(port, () => {
console.log(`Server running on port ${port}`)
});

## Start Server
`node index.js`

## Install Mlab

## Install Node Js

## Install newman
`npm i newman`



