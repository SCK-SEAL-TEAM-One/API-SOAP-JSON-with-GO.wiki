# คำสั่งการกำหนด Docker File
### การสร้าง Base Image Docker file
`FROM <image>:<tag>`

ตัวอย่าง
`FROM golang:1.10.3`

### การกำหนด Working Directory ใน Image
เอาไว้สำหรับ RUN, CMD และ COPY ใน Docker file

`WORKDIR /<directory>`

ตัวอย่าง
`WORKDIR /go`

### การคัดลอก File Project ของเราทั้งหมด ไปใส่ใน Docker Image ที่เราสร้างไว้
`COPY . /<directory`  "_." หมายถึง เอาทั้งหมด_

ตัวอย่าง
`COPY . /go`

### คำสั่งการ Run ใน Command
`RUN <command>`

ตัวอย่าง

* `RUN go get -v -d github.com/gin-gonic/gin gopkg.in/mgo.v2`

* `RUN go test holiday/...`

* `RUN go build -o ./bin/holiday holiday/main`

### คำสั่งการกำหนด Environment Variable ใน Docker File
`ENV <key> <value>`

ตัวอย่าง

* `ENV ENV development`
* `ENV PORT 3000`
* `ENV MONGO_URL mongodb://mongo:27017`

### คำสั่งการ Port ใน Container ตอน RUN Image 
`EXPOSE <port>`

ตัวอย่าง
`EXPOSE 3000`

### การกำหนด Default Command ซึ่งมีได้แค่อันเดียว
`CMD <command>`

ตัวอย่าง
`CMD ./bin/holiday`

# คำสั่งการใช้ Docker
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