Setup MongoDB using Docker

Setup Virtual machine for running containers (vagrant) - this is a Ubuntu with docker installed
```cmd
REM Add Ubuntu with Docker box
vagrant box add williamyeh/ubuntu-trusty64-docker
REM Init a new machine
vagrant init williamyeh/ubuntu-trusty64-docker
```
Update vagrantfile to enable 'public_network'

Setup mongoDB docker
```cmd
REM Start the virtual machine
vagrant up
REM Connect to the machine
vagrant ssh
REM Install mongo docker
docker pull mongo
REM start mongo on port 27017
docker run --name some-mongo -d mongo
```

docker ps
docker logs [container name]
