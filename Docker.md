# Docker
## Commands
- Build image:
`docker build -t roboshi .`

- Run container:
```
docker run --name roboshi -d \
   -e DISCORD_BOT_TOKEN=<bot_token> \
   -e PROFILE=<environment> roboshi
```

- See running containers:
`docker ps -a`

- Stop container:
`docker stop roboshi`

- Delete container:
`docker rm roboshi`

- See images:
`docker images`

- Cleanup unused images: 
`docker image prune`

- Cleanup old docker versions, images and containers:
`docker system prune -a -f`