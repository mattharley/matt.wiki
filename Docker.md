# Docker on Ubuntu
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 36A1D7869245C8950F966E92D8576A8BA88D21E9
sudo sh -c "echo deb https://get.docker.io/ubuntu docker main > /etc/apt/sources.list.d/docker.list"
sudo apt-get update
sudo apt-get install lxc-docker
```

# Enable the Docker API
```
# Something like this...
sudo su -c "echo \"DOCKER_OPTS='-H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock'\" >> /etc/default/docker"
```
# Credits
* http://askubuntu.com/questions/472412/how-do-i-upgrade-docker
* http://www.virtuallyghetto.com/2014/07/quick-tip-how-to-enable-docker-remote-api.html