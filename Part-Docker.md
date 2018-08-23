# คำสั่งการเขียน Docker File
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
### คำสั่งการสร้าง Docker image 

`docker build -t holiday:1.0.0 .`

### คำสั่งการดู Docker Image ทั้งหมด

`docker images`

### คำสั่งการสร้าง Containner

`docker run [option] [ชื่อ image] [command]`

* [option] คือ option ต่างๆ เช่น -p คือ map port ฯลฯ
* [ชื่อ image] คือ ชื่อของ image ที่เราจะ run
* [command] คือ command ที่ต้องการทํา เมื่อ container start แล้ว

ตัวอย่าง

* `docker run -d --name holiday -p 3000:3000 holiday-app`

* `docker run -d -p 3000:3000 --link pedantic_spence:mongo -e MONGO_URL="mongodb://mongo:27017"  holiday-app`

โดย

* `--name holiday` เป็นการตั้งชื่อ Containner ว่า holiday

* `-p` เป็นการ map port ระหว่างเครื่องของเราและ Container

* `holiday-app` เป็นชื่อ Image ที่เราเรียกใช้

* `--link` เป็นการเชื่อม Containner ระหว่างกัน ในที่นี้เราต้องการให้รู้จัก Containner ของ Mongo ด้วย

### คำสั่งการตรวจสอบสถานะ Container 
เป็นการตรวจสอบสถานะ Container ที่กำลังทำงานอยู่ 

โดยใช้ `docker ps`

หรือถ้าหากต้องการดูรายการ Container ทั้งหมด ไม่ว่าจะเป็น Container ที่กำลังทำงานอยู่และหยุดทำงานไปแล้ว 

โดยใช้ `docker ps -a`

### คำสั่งดู Log ของ Image 
เมื่อต้องการดู Log การทำงาน Image จะใช้คำสั่ง `docker logs -f <container name>`

ตัวอย่าง
`docker logs -f holiday-app`

### คำสั่งที่เรียกใช้ Command ใน Image
เมื่อต้องการจะใช้ command ใน Image นั้นๆ เราจะใช้คำสั่ง `docker exec -it <container name> bash`

ตัวอย่าง `docker exec -it holiday-app bash`

### คำสั่งการหยุด Container
เมื่อต้องการให้ Container หยุดทำงานจะต้องใช้คำสั่ง `docker stop` ตามด้วย `<Container ID>` หรือ `<Name>` ที่ใช้อ้างอิง Container

ตัวอย่าง `docker stop holiday-app`

### คำสั่งการลบ Container
เมื่อไม่ใช้งาน Container นั้นแล้ว ไม่อยากจะใช้ต่อสามารถลบ Container ได้ด้วยคำสั่ง `docker rm` ตามด้วย `<Container ID>` หรือ `<Name>` ที่ใช้อ้างอิง Container

ตัวอย่าง `docker rm holiday-app`