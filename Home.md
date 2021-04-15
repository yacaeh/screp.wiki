Upload golang server on heroku.

1. Need to set heroku setting => reveal config => GOVERSION = 1.13
2. You can't use specific port in heroku, instead you should use given port number, you can't use 433, 80 port. use `os.Getenv("PORT")` instead,
3. Your branch must be on master to push commits to heroku git.
4. You can't write disk on heroku. You can use it for serve only.
