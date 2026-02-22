# How to set Deployment environment variables via Heroku CLI

1. Make sure Heroku cli & Git is installed: (https://devcenter.heroku.com/articles/heroku-cli)[https://devcenter.heroku.com/articles/heroku-cli]
2. Login to your heroku account via the command 
  ```bash
  heroku login
  ```
3. Open Powershell in Project's folder on Device: Shift + RightClick
  ```bash
  heroku git:remote -a healthcare-solutions-api
  ```
  _Make sure that git remote is added to the folder._
  ```bash
  heroku plugins:install heroku-config
  ```
4. Open Project's env folder: cd config
  ```bash
  heroku config:push --file config.env
  ```
5. Use this to verify:
  ```bash
  heroku config
  ```
