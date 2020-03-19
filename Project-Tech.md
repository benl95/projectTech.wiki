# Week 1

In the first week of Project Tech the project we will be working on for the coming 8 weeks had been introduced and explained to us. The assignment is to design and build a web application of a dating site based on HTML/CSS/Javascript/Node.js and MongoDB. 

The first 6 weeks of the project starts of with an individual assignment where we design and build a feature of a dating application. 

During the first lesson we got introduced to Github where we will be working in to store the progress of the application and our personal wiki. 

`Git is a version control system for tracking changes in your computer files and coordinating work on those files among other people`

Git makes it easier to work on a project individually and in group projects, because there will always be a central point where the project will be stored. 

**What I learned and did:**

1. In the first week we learned the basics of markdown through an interactive tutorial. 
2. Learned the basics of Github through Github - Octocat assignment: https://github.com/cmda-bt/pt-course-19-20/issues/55
3. Did research on existing dating platforms, created a benchmark and a styleguide:

## Benchmark

# Tinder 

Tinder is een datingapplicatie voor smartphones die gebruikers elkaar laat beoordelen op basis van hun profielfoto's en bio. Dit kunnen ze doen door naar recht (interesse) te swipen of naar links (geen interesse). Indien beide gebruikers aan hebben gegeven geïnteresseerd te zijn in elkaar worden zij een 'match' en kunnen vervolgens met elkaar chatten om uiteindelijk op een date te kunnen gaan. 

## User intentions

- Looking for relationship
- Looking for fun
- Looking for date

## User search 

- Man looking for women
- Woman looking for men
- Man looking for men
- Woman looking for women

## User actions 

- Registering
- Uploading profile picture
- Update/write something in your bio
- Chatting
- Upgrade account (Tinder Plus & Gold)

## Playful user interactions

- Swipe right
- Swipe left
- 'Super' like
- Sending gif's
- Sending images

# Lexa

Lexa is een dating-service opgericht in 2002 door Rob Koster en Nathan Skwortsow. Lexa behoort tot één van de grote online dating websites. 

## User intentions

- Dating
- Looking for a relationship 

## User search

- Ik zoek een man
- Ik zoek een vrouw
- Regio 
- Leeftijd tussen .. en .. 

## User actions 

- Registering
- Filling out profile
- Search for singles 
- Chat 

## Playful user interactions

- Favorieten
- Flirt
- Boost kopen
- Populaire singles
- Incognito (anoniem singles bekijken)

# Happn 

Happn is een op locatie gebaseerde dating-app waar gebruikers pas aan elkaar getoond worden wanneer ze bij elkaar in de buurt zijn of in het verleden elkaar hebben voorbij gelopen. Gebruikers kunnen elkaar 'liken' of 'disliken' en vervolgens met elkaar chatten als zij een match zijn. 

## User intentions

- Looking for fun
- Looking for friends
- Looking for love

## User search 

- Man looking for women
- Woman looking for men
- Man looking for men
- Woman looking for women

## User actions 

- Like/Dislike
- Chat

## Playful user interactions

- Favorite
- Timeline

Inzichten:

The functionalities of the dating applicaties are for the biggest part pretty much the same. 

- Users can register
- Users can like/super like each other
- Users can send each other messages
- Users can fill in their preferences when they are searching for matches. 

What I saw in these applications is that the screen flows are pretty simple and minimalistic. The designs of Happn and Tinder are minimalistic and pleasing to the eye. 

For the design of my dating application I will use a minimalistic design, because I think this will make the experience for the user better.

## Style guide 

<img width="599" alt="Schermafbeelding 2020-03-19 om 20 50 14" src="https://user-images.githubusercontent.com/43675725/77109158-bb7aac80-6a23-11ea-9be3-34ff71f88a73.png">

## Week 2

During the second week I did the assignment **Run the command line** in the terminal. This tutorial learns you the basics of working in the command line. 

**What I learned:**

- ls = print files in the directory you are currently working in
- cd <directory> = change directory to given directory 
- mkdir <directory> = create new directory 

## Host a static website via Github pages

https://github.com/turiguilano/githubpages

Made a new repo and cloned it locally. Created a /docs directory with a index.html file in it. Pushed the changes to git and hosted the static website on Github.

**What I Learned:**

The order to commit something to Git and save it is:

1. git add .<file> or git add . 
2. git commit -m "commit message"
3. git push

## Homework

## Job Stories

_Wanneer ... wil ik ... zodat ik ..._

1. **Wanneer** ik een match krijg **wil ik** deze een bericht sturen **zodat ik** kennis kan maken. 
2. **Wanneer** ik iemand zijn profiel zie, **wil ik** kunnen zien naar wat voor muziek diegene luistert **zodat ik** kan zien of we dezelfde smaak hebben. 
3. **Wanneer** een match na een kennismaking niet een match blijkt **wil ik** deze kunnen verwijderen, **zodat ik** alleen gekwalificeerde matches heb. 
4. **Wanneer** ik een match heb gemaakt **wil ik** daar een melding van krijgen **zodat ik** daarna met diegene kan chatten. 
5. **Wanneer** ik op zoek ben naar matches **wil ik** in een bepaalde stad kunnen zoeken **zodat ik** matches krijg in de stad waar ik woon. 

## HTML breakdown job story

Job Story:

_**Wanneer** ik iemand zijn profiel zie, **wil ik** kunnen zien of we naar dezelfde muziek luisteren **zodat ik** kan zien of we dezelfde smaak hebben._ 

### Design screens based on the style guide:

![Dating UI](https://user-images.githubusercontent.com/43675725/77110451-e534d300-6a25-11ea-94a4-8baa60e4746f.png)![Settings menu](https://user-images.githubusercontent.com/43675725/77110446-e36b0f80-6a25-11ea-965c-9c3682dc26d4.png)![Add songs](https://user-images.githubusercontent.com/43675725/77110448-e534d300-6a25-11ea-8d6e-8bc9b33d185b.png)![My playlist](https://user-images.githubusercontent.com/43675725/77110457-e6fe9680-6a25-11ea-9f86-0cc2660e3478.png)![iPhone X-XS-11 Pro – 1](https://user-images.githubusercontent.com/43675725/77110456-e6660000-6a25-11ea-8e6e-2a4a0009a5ff.png)

### Wireflow

### Static website 

Created the static website with the template engine Handlebars. I chose the template engine Handlebars because it seemed like the most beginner friendly template engine and the use of handlebars was pretty simple. 

# Week 3

During this lab I got feedback on my static website. I got the following feedback: 

https://github.com/cmda-bt/pt-course-19-20/issues/109

## Homework 

### Research on templating engines and packages:

Templating engine:

JavaScript template engines are often used when writing thick JS-clients or as "normal" template engines when using server-side js like Node.js.

Instead of cluttering the code by generating HTML using string concatenating etc., you instead use a template and interpolate the variable in them.

For instance in the example bellow you pass in an array foo to the template engine which then interpolates (replaces the placeholder ${data}) with item i from the array foo:

```html
<header> {{>title}} </header>

```

Source: https://stackoverflow.com/questions/9547028/what-is-a-template-engine

I chose for the templating engine Handlebars because out of the three template engines it seemed like the most obvious one to me and I could actually understand how it worked. 

Packages: 

The packages I will be using are the following:

1. Handlebars
2. Body-parser

Body-parser is a middleware that parses incoming request bodies in a middleware before your handler, available under the req.body property.

I will be using body-parser for the form I'm going to create so users can add songs to their playlist.

3. Express 

Express is a Node.js module web framework. I will be using express to host the website locally.

4. Nodemon 

I will be using Nodemon as package because it automatically refreshes the Node application when the files change in the directory. This makes my work flow easier and more efficient. 

# Week 4

## Linters research 

According to Wikipedia:

_is a tool that analyzes source code to flag programming errors, bugs, stylistic errors and suspicious constructs._

Linters can perform static analysis, enforce configuration flags, check for compliance with a given style-guide or security rule and a lot more. Linters are also used as a way to standardize code. Standardizing your code is a great way to move the conversation to a more productive level.

There are lots of linters for different programming languages, configuration files and software integrations.

Some examples of for linters for Javascript are:

* ESLint
* JSHint
* JSLint

I installed the ESLint package and used the Wes Bos configuration in combination with the npm package Prettier. 
This makes the code structured and easy to read for other people. The use of the package Prettier seems really obvious to me. On the other hand I understand why ESLint is used, but right now I don't really see it as a added value to my workflow. 

## MoScoW Method

Job story:

_**Wanneer** ik iemand zijn profiel zie, **wil ik** kunnen zien of we naar dezelfde muziek luisteren **zodat ik** kan zien of we dezelfde smaak hebben._ 

Must have:

- Form to add songs to playlist
- Database to store the songs in
- Render the songs from the database to the template engine
- Update songs 
- Make users

# Week 5 

Branch based workflow:

The corea idea behind branches is that all feature development should take place in a dedicated branch instead of the master branch. This makes it easy for multiple developer to work on a particular feature without changing the master code. This also means that the master code will never contain broken code.

Pull-request: 

The git pull command is used to fetch and download content from a remote repository and immediately update the local repository to match that content.The git pull command is a combination of two other commands: git fetch and git merge.

Merging: 

Merging is incorporating changes from the named commits into the current branch. When a developer is done working on a feature he/she can merge the code into the master branch.

Forking: 

Forking is copying a repo, with all its history for me to commit to. Forking can be used when you want to contribute to someone else's project or you want to use it as a starting point for your own project. 




