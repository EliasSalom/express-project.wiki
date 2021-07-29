# Database
to use the database
> update the WSL
```sh
sudo apt update
```
> install PostgreSQL
```sh
sudo apt-get install postgresql-12
```
> check if the PostgreSQL work
```sh
sudo service postgresql start
```
> To manage or check the database service, use:`sudo service postgresql #(status|start|stop)#`
```sh
sudo service postgresql status # for checking the status of your database
sudo service postgresql start # to start running your database
sudo service postgresql stop # to stop running your database
```