# ExpressJS

![](https://i.cloudup.com/zfY6lL7eFa-3000x3000.png)

## **Installation**
> > npm install -g express-generator

***

## **Generata Project via cli**

> > express <project_name> <options>

**example**
> > express SynExpress --hbs --view hbs --css sass --git

**_description_**

--hbs is support handlebars template

--view hbs is choose handlebars as view template

--css sass is set using css preprocessing to sass

--git is add .gitignore to project

***

## Run server
**First method**
> > node bin/www

**Second method (run server by nodemon)**
1. Install nodmon for development server
> > npm install -g nodemon

2. Run server by...
> > nodemon bin/ww

Specific PORT by
> > PORT=<NUMBER> nodemon bin/www

***