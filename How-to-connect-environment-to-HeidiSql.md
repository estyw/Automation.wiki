Heroku side:
* Go to this page: https://dashboard.heroku.com/apps/audyx-alpha ->settings
* Click on 'Reveal Config Vars'
Near DATABASE_URL copy all line :
postgres://xjcottlmnffiwy:lY-Vbriyk1VNkOBsJXgWDt2dvy@ec2-46-137-73-65.eu-west-1.compute.amazonaws.com:5432/d4lhvei76encog

HeidiSQL side:
* Open app, if new environment(PR/beta) click on new then rename to relevant PR/other
* Change Network type to postgre
* Paste the link above:
 *   Database: d4lhvei76encog
 *   Port: 5432
 *   Hostname: ec2-46-137-73-65.eu-west-1.compute.amazonaws.com
 *   Password: lY-Vbriyk1VNkOBsJXgWDt2dvy
 *   Username: xjcottlmnffiwy
* Then click save