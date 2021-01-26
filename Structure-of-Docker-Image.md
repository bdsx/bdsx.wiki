[https://github.com/bdsx/bdsx-docker](https://github.com/bdsx/bdsx-docker)  
The bdsx image will clone the git project at `/root/bdsx`

* Dockerfile
```dockerfile
FROM alpine
EXPOSE 19132
COPY ./entrypoint.sh /root/entrypoint.sh

RUN apk update
RUN apk add freetype git nodejs npm wine

WORKDIR /root
RUN mkdir bdsx
WORKDIR /root/bdsx
RUN git init
RUN git config pull.ff only
RUN git remote add upstream https://github.com/karikera/bdsx.git

ENTRYPOINT /root/entrypoint.sh
```
* entrypoint.sh
```sh

cd /root/bdsx
if [ ! -d ./bdsx ]
then
    git pull upstream master
fi
./bdsx.sh -y
```