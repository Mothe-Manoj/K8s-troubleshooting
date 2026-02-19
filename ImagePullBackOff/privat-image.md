# Private Image

## Create a Secret by providing Docker credentials on the command line

```
kubectl create secret docker-registry demo \
  --docker-server=https://index.docker.io \
  --docker-username=manojhub2002 \
  --docker-password=token\
  --docker-email=mothemanoj02@gmail.com
```

## restart the deployment

```
kubectl rollout restart deployment nginx-deployment
```


