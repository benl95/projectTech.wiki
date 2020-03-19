# Week 1

In the first week the assignments where to create a boilerplate for the Node app I'm going to create and download a package with it. I created a package.json file through the terminal and included it with the correct name, version and other meta data. 

```node.js

{
  "name": "featuredatingapp",
  "version": "1.0.0",
  "description": "feature voor de dating app voor project tech",
  "main": ".mongorc.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/benl95/projectTech.git"
  },
  "keywords": [
    "feature",
    "music",
    "playlist",
    "dating",
    "application"
  ],
  "author": "Ben Langenberg",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/benl95/projectTech/issues"
  },
  "homepage": "https://github.com/benl95/projectTech#readme"
}

```

I also created a server with the express package and set up some routes for the  contact page and the about page.

```javascript 
const express = require('express');

const app = express();

//Set static folder
//app.get('/', (req, res) => {
//    res.sendFile(__dirname + '/index.html');
// });

app.use(express.static('public'));

app.get('/about', (req, res) => {
    res.send('About page');
});

app.get('/contact', (req, res) => {
    res.send('Contact page');
});

const PORT = process.env.PORT || 5000;

app.listen(PORT, () => console.log(`Server started on port ${PORT}`));

```

# Week 2

In the second week for backend we had to do the query assignment. In this assignment you create a route and instead of sending a html file you send a .mp3 file to render. 

```javascript

app.get('/mp3', (req, res) => {
    res.sendFile(path.join(__dirname,
        'public', 'sample.mp3'));
});

```

To render dynamic data instead of static HTML files I installed template engines and tried them out to see which one works the best for me. I tried: handlebars, ejs and pug. Handlebars made the most sense to me and it was easy for me to understand it. I created a views folders and set up some routes to render a page using the template engine. I gave the page a title so the data is dynamic. 

```node.js
// Handlebars setup
app.engine('handlebars', expbs({
    defaultLayout: 'main',
    layoutsDir: path.join(__dirname, 'views/layouts')
}));

app.set('view engine', 'handlebars');

app.get('/', (req, res) => {
    res.render('index', {
        title: 'Seek matches'
    });
});
```

# Week 3 

In the third week I had a assignment to create a page where I will use a form to receive user input, store that input temporarily on the server and render it back to the user as feedback. This assignment was actually very convenient because it was exactly what I was going to use for my job story 

```node.js

app.use(bodyParser.urlencoded({
    extended: true
}));

app.use(bodyParser.json());

app.post('/playlist', (req, res) => {
    // res.end(JSON.stringify(req.body));
    console.log(req.body);
    res.render('/playlist-added', {
        data: req.body
    });
});

```

# Week 4 

In the fourth week I started to work on my feature and I needed to start using a database to store the data for my playlist in it and render that data to the user. For the database I used MongoDB Atlas. I chose MongoDB Atlas because it works in the cloud and because of that I don't store data locally on my computer which is convenient. 

```node.js
const {
    MongoClient
} = require('mongodb');
require('dotenv').config()

// MongoDB connection setup
async function main() {

    const uri = 'mongodb+srv://admin:' + process.env.DB_PASS '@projecttech-a3phf.mongodb.net/test';


    const client = new MongoClient(uri);

    try {
        // Connect to the MongoDB cluster
        await client.connect();

        // Make the appropriate DB calls
        await listDatabases(client);

    } catch (e) {
        console.error(e);
    } finally {
        await client.close();
    }
}

main().catch(console.error);

// Database function retrieve list databases

async function listDatabases(client) {
    databasesList = await client.db().admin().listDatabases();

    console.log("Databases:");
    databasesList.databases.forEach(db => console.log(` - ${db.name}`));
};

```

# Week 5

Week 5 was the last week before we had to hand in the feature for the individual assessment. Before I started working on the feature I installed Mongoose as a package to help me make schema's for in the database. This made it much easier for me. 

I had a hard time making using a form to post data to the database and eventually render it back to the application so the user could add music to their playlist. 

```node.js

const mongoose = require('mongoose');


// Mongoose connection setup
const uri = 'mongodb+srv://admin:' + process.env.DB_PASS + '@projecttech-a3phf.mongodb.net/test'

mongoose.connect(uri || 'mongodb://localhost/playlist', {
    useNewUrlParser: true,
    useUnifiedTopology: true
});

mongoose.connection.on('connected', () => {
    console.log('Mongoose is connected');
});

// Model 
const PlayList = mongoose.model('PlayList', Schema)


// Routing songs and posting data to MongoDB
app.post('/songs', (req, res) => {
    const new_PlayList = new PlayList({
        song: req.body.songName,
        artist: req.body.artistName
    });
    new_PlayList.save((error) => {
        if (error) {
            console.log('There is an error');
        } else {
            console.log('Songs have been successfully added');
        }
    });
});

// Get playlist data from DB and render it on HBS
app.get('/playlist', (req, res) => {
    PlayList.find({}, function (err, playlists, ) {
        if (err) return handleError(err)
        res.render('playlist', {
            playlists: playlists,
            title: 'Your playlist'
        })
    })
})

```






