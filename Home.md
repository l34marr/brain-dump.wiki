# ReactJS
* [create-react-app](https://blog.logrocket.com/getting-started-with-create-react-app-d93147444a27/)
* [Default Property](https://blog.logrocket.com/a-complete-guide-to-default-props-in-react-984ea8e6972d/)
# Docker
* [Build Using NodeJS Project](https://www.docker.com/blog/getting-started-with-docker-using-node-jspart-i/)
```
# docker build --tag node-docker .
Sending build context to Docker daemon   13.3MB
Step 1/7 : FROM node:12.18.1
12.18.1: Pulling from library/node
81fc19181915: Pull complete
ee49ee6a23d1: Pull complete
828510924538: Pull complete
a8f58c4fcca0: Pull complete
33699d7df21e: Pull complete
923705ffa8f8: Pull complete
5fa4fa08e10b: Pull complete
7f3e893e40e2: Pull complete
1b42cd4fbcb0: Pull complete
Digest: sha256:2b85f4981f92ee034b51a3c8bb22dbb451d650d5c12b6439a169f8adc750e4b6
Status: Downloaded newer image for node:12.18.1
 ---> f5be1883c8e0
Step 2/7 : WORKDIR /app
 ---> Running in 1bc6149c8c2a
Removing intermediate container 1bc6149c8c2a
 ---> 1b09cd93ab8c
Step 3/7 : COPY package.json package.json
 ---> afa4d7b77d64
Step 4/7 : COPY package-lock.json package-lock.json
 ---> cc6e67c67a50
Step 5/7 : RUN npm install
 ---> Running in 60b091891505
npm WARN read-shrinkwrap This version of npm is compatible with lockfileVersion@1, but package-lock.json was generated for lockfileVersion@2. I'll try to do my best with it!
npm WARN docker-nodejs@1.0.0 No description
npm WARN docker-nodejs@1.0.0 No repository field.

added 118 packages from 74 contributors and audited 118 packages in 6.252s

7 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

Removing intermediate container 60b091891505
 ---> 4ad7678a7bb9
Step 6/7 : COPY . .
 ---> 3dd6ba9d9faa
Step 7/7 : CMD [ "node", "server.js" ]
 ---> Running in b9981c3a7af7
Removing intermediate container b9981c3a7af7
 ---> 3854042442e8
Successfully built 3854042442e8
Successfully tagged node-docker:latest
```