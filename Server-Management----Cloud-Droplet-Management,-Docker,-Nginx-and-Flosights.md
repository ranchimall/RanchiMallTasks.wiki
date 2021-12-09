## Helpful commands 

  - sudo docker system df -v
  - sudo docker system prune -a --volumes
  - sudo docker du 
  - sudo du -sh *
  - sudo df -h 
  - sudo docker rmi <imageid>
  - sudo docker container stop <containerid> && sudo docker container rm <containerid>
  - journalctl --vacuum-size=100M
  - journalctl --vacuum-time=10d
  
## Flatten docker container 
https://stackoverflow.com/questions/51600673/reclaim-disk-space-after-removing-file-from-docker-container

  - docker export \<CONTAINER ID\> | docker import - flatten-container:latest



