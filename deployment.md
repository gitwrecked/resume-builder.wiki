### Heroku 
#### Web Deploy
1. go to [Heroku](https://dashboard.heroku.com/)
2. login in
3. select app
4. select deploy
5. scroll to manual deploy and choose branch

#### Command Line Deploy, 
0. pre-requisite: install [Heroku toolbelt](https://devcenter.heroku.com/articles/heroku-command) 
1. `heroku login` 
2. `git add . `
3. `git commit -m "message"`
4. `heroku config:set MONGOLAB_URI=// url : 'mongodb://<username>:<password>@ds011933.mlab.com:11933/gw_resume-builder'
5. `git push heroku branchName:master`
6. `heroku open`
7. `heroku logs`

#### Remove app and fresh deploy
1. `git remote rm heroku`
2. `heroku create resume-builder5`

View app at `https://resume-builder5.herokuapp.com/`