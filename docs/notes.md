docker notes
============

the main thing to figure out was where to save the deadlines so they stay after the container gets removed

the api writes the json file in the data folder and docker mounts a named volume there so a new container can read the same file

git notes
=========

keeping the docker setup and the docs in separate commits makes it easier to see what changed and check it in the pull request

vps deployment notes
====================

the server already had other containers using some ports so i checked the running containers and picked port 3010 for this project

git and docker were already installed on the hostinger ubuntu server. i cloned the repository built the image and checked the health endpoint from the server and from a browser
