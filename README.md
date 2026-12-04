# campus deadline api

a small api for course deadlines using node and express

## run with docker

```sh
docker build -t campus-deadline-api .
docker run -d --name campus-deadline-api -p 127.0.0.1:3000:3000 -v campus-deadline-data:/app/data campus-deadline-api
```

open http://localhost:3000 to see the routes or http://localhost:3000/health to check it

the data stays in the docker volume and no env values are needed

to stop and remove the container:

```sh
docker stop campus-deadline-api
docker rm campus-deadline-api
```

## deploy on a vps

install git and docker if needed: https://docs.docker.com/engine/install/ubuntu/

```sh
sudo apt update && sudo apt install -y git
git clone https://github.com/mohammadAlaydi/campus-deadline-api.git
cd campus-deadline-api
docker build -t campus-deadline-api .
docker run -d --name campus-deadline-api --restart unless-stopped -p 3010:3000 -v campus-deadline-data:/app/data campus-deadline-api
curl http://localhost:3010/health
```

open port 3010 if needed or pick another port if its already in use

## production url

http://72.61.85.187:3010/

this is a public demo so anyone can read or change the deadlines
