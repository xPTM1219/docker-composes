# docker-composes
This repo contains docker compose files to easily spin up containers with the
correct settings.

## Info

### Compose files names

I have renamed all Docker Compose files to their corresponding service names.

Just make sure you use the correct file, for example:

```bash
docker compose -f searxng.yaml up -d
```

### Volumes

I have updated every volume to be created inside a folder called `volumes`,
this keeps everything organized.

