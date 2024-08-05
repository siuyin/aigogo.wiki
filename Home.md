# Overview

## Front-end
[func main()](https://github.com/siuyin/aigogo/blob/db1c85ef9c8d3e881d69f8ec48a50c74582d40ca/cmd/aigogo/main.go#L78C1-L96C1)

[file](https://github.com/siuyin/aigogo/blob/main/cmd/aigogo/main.go)

## Back-end

# Build
```
skaffold build
```

[skaffold.yaml](https://github.com/siuyin/aigogo/blob/main/skaffold.yaml)

[Dockerfile](https://github.com/siuyin/aigogo/blob/main/Dockerfile)

# Deploy
Cloud Run:

Enter secrets and variables in to environment variables:
* API_KEY : your secret API_KEY
* MAPS_API_KEY : your secret API KEY
* DEPLOY : PROD

