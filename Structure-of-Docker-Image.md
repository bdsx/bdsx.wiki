> It's the document about bdsx@1.x

The bdsx image will uses `node.js` and `wine` on `alpine linux`.  
and install bdsx with npm.

* `/root/bdsx` - The project directory. Made with examples. The entry of the script.

* `/root/.bds` - BDS directory. It has `server.properties`

The bdsx image will start with launch. It's connectable without any configuration.

* Dockerfile - [version] is filled up with the image version.
```dockerfile
FROM alpine

RUN apk update
RUN apk add freetype nodejs npm wine
RUN npm i -g bdsx@[version] -g
RUN echo [version]&bdsx i -y
RUN echo [version]&bdsx example ~
/bdsx
WORKDIR ~/bdsx
EXPOSE 19132

ENTRYPOINT /usr/bin/bdsx ~/bdsx
```

