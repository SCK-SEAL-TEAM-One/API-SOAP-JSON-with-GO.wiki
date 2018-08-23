
`FROM golang:1.10.3`

### Set directory to work

`WORKDIR /go`

### Copy source code 
`COPY . /go`

### Install dependency
`RUN go get -v -d github.com/gin-gonic/gin gopkg.in/mgo.v2`

### Go test 
`RUN go test holiday/...`

RUN go build -o ./bin/holiday holiday/main

ENV ENV development
ENV PORT 3000
ENV MONGO_URL mongodb://mongo:27017

EXPOSE 3000
CMD ./bin/holiday

# คำสั่ง docker
docker build -t holiday:1.0.0 .

docker images

docker run -d --name holiday -p 3000:3000 holiday-app

docker run -d -p 3000:3000 --link pedantic_spence:mongo -e MONGO_URL="mongodb://mongo:27017"  holiday-app

docker ps

docker ps -a

docker logs -f holiday-app

docker exec -it holiday-app bash

docker stop holiday-app

docker rm holiday-app