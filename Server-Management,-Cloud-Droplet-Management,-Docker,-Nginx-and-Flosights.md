## Helpful commands 

### Docker
  - sudo docker system df -v
  - sudo docker system prune -a --volumes
  - sudo docker du 
  - sudo docker rmi <imageid>
  - sudo docker container stop <containerid> && sudo docker container rm <containerid>
  - sudo docker exec -it <running-container> /bin/sh
  - sudo docker run -it image_name sh

### Unix systems
  - sudo du -sh *
  - sudo df -h 
  - journalctl --vacuum-size=100M
  - journalctl --vacuum-time=10d
  
## Flatten docker container 
https://stackoverflow.com/questions/51600673/reclaim-disk-space-after-removing-file-from-docker-container

  - docker export \<CONTAINER ID\> | docker import - flatten-container:latest

## Process to clean the memory in a new server 
1. journalctl --vacuum-size=100M
2. Find the system memory available at root folder by running the command, sudo df -h
3. From that, find the biggest folders which will typically be /home , /var , /var/log , /var/lib/docker
4. Drop the unnecessary Docker containers, images and volumes. sudo docker container stop <id> && sudo docker container rm <id> , sudo docker rmi <imagename>, sudon docker volume rm <volumename> , sudo docker system prune -a 
5. Figure out how to flatten a Docker container and import it again 
6. Remove unnecessary backups and folders from home by identifying the biggest size of files 

## Backup Procedures
1. Take weekly backup of Flosight Main from Stevejobs to Google Drive
2. Take weekly backup of Flosight TestNet from RanchiMall1 to Google Drive
3. Take weekly backup for Token Tracker Main from Stevejobs to Google Drive
4. Take weekly backup for Token Tracker TestNet from RanchiMall1 to Google Drive
5. Prepare bootstrap from weekly backup for Flosight Main
6. Make sure you backup the data once, before deleting the old one.

## How to install and use Gdrive 
### Installation 
https://tecadmin.net/install-go-on-ubuntu/

1. Download the source files -    
```  
wget https://dl.google.com/go/go1.16.4.linux-amd64.tar.gz  
sudo tar -xvf go1.16.4.linux-amd64.tar.gz  
sudo mv go /usr/local  
export GOROOT=/usr/local/go  
export GOPATH=$HOME/Dev  
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH  

go get github.com/prasmussen/gdrive ```  

The gdrive binary should now be available at $GOPATH/bin/gdrive

### Usage  
https://www.youtube.com/watch?v=iZ16v__TpXU  
  
1. gdrive upload filename  
2. gdrive list  
3. gdrive download fileuniqueid( retrieve from the list )  
```

### ssh into docker
1. ssh unix_account@server_name.org
2. sudo docker container ls
3. sudo docker exec -it <container_name> /bin/sh
4. sudo docker exec -it e960eb376abd /bin/sh
