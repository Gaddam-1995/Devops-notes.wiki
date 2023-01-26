1) Docker composes of YML files
2) YML files consists of versions
3) Version 1 will not use for all of the projects
4) In version 2 services feature is available
5) In version3 swarm feature is available


-----------------------------------------------------------------
1)docker run ubuntu cat /etc/*release*

       This command specifies the specific version of ubuntu container


---------------------------------------------------
docker container rm $(docker container ls -aq)
This command will delete all containers that are available