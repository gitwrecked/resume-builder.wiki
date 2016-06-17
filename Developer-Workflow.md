### basic flow
1. `git checkout dev`
1. `git pull`
1. `git checkout -b feature/<nameOfFeature>`
1. write code
1. run `gulp ci` task, ensure every task passes
1. `git add -A`
1. `git commit -m "feature changes"`
1. `git push -u origin feature/<nameOfFeature>`
1. open pull request to merge to `dev`
1. ci automatically kicked off through `travis-ci`, wait for pass
1. dev reviews & merges pr to `dev`, deletes branch
1. `heroku` deploys `dev` snapshot

### pull request guidelines
1. ensure code has been formatted
1. ensure test cases have been written for new logic/components
1. ensure code is well commented for new logic/components
1. deploy through heroku to check if anything broke