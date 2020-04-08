Here is where you will find useful developer information.

# Setting up MariaDB 5.5.x in Docker
Currently the CDB is know to run well with 5.5.x as it is the same version that is installed with Redhat linux distribution. If you are using a debian based linux system you may want to deploy the correct version of mysql using docker instead of forcing install of this older package. Below you will find the instructions for setting this up: 

```bash
sudo apt-get install mysql-client-5.7 docker docker.io docker
sudo groupadd docker
sudo usermod -aG docker darek
# You may need to reboot after this... Logging out and in didn't work for me.

# make sure docker is running
sudo service docker status

# Create mariadb container
docker run -p 3306:3306 --name mariadb -e MYSQL_ROOT_PASSWORD=cdb -d mariadb:5.5.64-trusty 

# Next time you just need to run this command  `docker container start mariadb` to start up the same database.
```
