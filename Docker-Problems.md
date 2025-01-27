## The "docker-credential-desktop" ERROR
I get this stupid error all the time:
```
ERROR: failed to solve: rust:1.84.0-slim: error getting credentials - err: exec: "docker-credential-desktop": executable file not found in $PATH, out: ``
```

Always can be fixed with this:

actaully this is a common error that can be solved by doing this: You should delete the line with `credsStore` from `~/.docker/config.json` or rename `credsStore` to `credStore`

[error getting credentials - err: exec: "docker-credential-desktop": 
](https://stackoverflow.com/questions/65896681/exec-docker-credential-desktop-exe-executable-file-not-found-in-path)

## The failed to authorize ERROR

I had a series of these errors:
```
ERROR: failed to solve: rust:1.84.0-slim: failed to authorize: failed to fetch anonymous token: Get "https://auth.docker.io/token?scope=repository%3Alibrary%2Frust%3Apull&service=registry.docker.io": proxyconnect tcp: dial tcp: lookup proxy.example.com: no such host

ERROR: failed to solve: rust:1.84.0-slim: failed to authorize: failed to fetch anonymous token: Get "https://auth.docker.io/token?scope=repository%3Alibrary%2Frust%3Apull&service=registry.docker.io": proxyconnect tcp: dial tcp: lookup proxy.example.com: no such host

```

What I did. I think it was the last two that worked
```
docker system prune -a
docker login --username $username

export DOCKER_BUILDKIT=0
export COMPOSE_DOCKER_CLI_BUILD=0
```

https://stackoverflow.com/questions/65601592/building-docker-image-fails-with-failed-to-fetch-anonymous-token-tls-handshake
