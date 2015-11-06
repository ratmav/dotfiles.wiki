# Local Image Creation

```bash
$ cd path/to/your/Dockerfile/
$ docker build -t your-local-image .
```

# Local Image Management

```bash
# List images:
$ docker images
# Pull image:
$ docker pull centos:centos7
# Delete image:
$ docker rmi hello-word
# Tag local image to the remote registry:
$ docker tag your-local-image private.registry.com:5000/your-local-image
# Login to registry:
$ docker login private.registry.com:5000
# Push image to remote registry:
$ docker push private.registry.com:5000/your-local-image
# Pull image from remote registry:
$ docker pull private.registry.com:5000/your-local-image
```

# Local Container Management

**NOTE**: Private Docker registries run in a container just like everything else. The server behind a private registry is just a regular box running Docker, which runs the registry container. The below commands reflect working with the registry container itself. See the [[ Private Docker Registry Build Log | Private Docker Registry Build Log ]] for how to stand up a private registry.

**NOTE**: The below command assumes an SSL certificate and key are present.

```bash
# Create and start registry container:
$ docker run -d -p 5000:5000 --restart=always --name registry \
  -v `pwd`/auth:/auth \
  -e "REGISTRY_AUTH=htpasswd" \
  -e "REGISTRY_AUTH_HTPASSWD_REALM=Registry Realm" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  -v /root/config.yml:/etc/docker/registry/config.yml \
  -v /root/certs:/certs \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/private.registry.com.crt \
  -e REGISTRY_HTTP_TLS_KEY=/certs/private.registry.com.key \
  registry:2
# Start registry container:
$ docker start registry
# Stop registry container:
$ docker stop registry
# List all containers:
$ docker ps -a # Drop "-a" option to only list running containers.
# Shell into running container:
$ docker exec -it registry bash
# Remove registry container:
$ docker rm registry
```