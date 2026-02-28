# PyGame
```
conda create --name monopoly python=3.9
conda install -c cogsci pygame

Collecting package metadata (current_repodata.json): done
Solving environment: failed with initial frozen solve. Retrying with flexible solve.
Solving environment: failed with repodata from current_repodata.json, will retry with next repodata source.
Collecting package metadata (repodata.json): done
Solving environment: failed with initial frozen solve. Retrying with flexible solve.
Solving environment: |
Found conflicts! Looking for incompatible packages.
This can take several minutes.  Press CTRL-C to abort.
failed

UnsatisfiableError: The following specifications were found
to be incompatible with the existing python installation in your environment:

Specifications:

  - pygame -> python[version='2.7.*|3.5.*']

Your python: python=3.9

If python is on the left-most side of the chain, that's the version you've asked for.
When python appears to the right, that indicates that the thing on the left is somehow
not available for the python version you are constrained to. Note that conda will not
change your python version to a different minor version unless you explicitly specify
that.

$ pip install pygame
Collecting pygame
  Downloading pygame-2.1.0-cp39-cp39-macosx_10_9_x86_64.whl (5.2 MB)
     |████████████████████████████████| 5.2 MB 701 kB/s
Installing collected packages: pygame
Successfully installed pygame-2.1.0
```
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
* [Fix npm WARN lockfileVersion](https://stackoverflow.com/questions/64813775/is-there-any-way-to-fix-package-lock-json-lockfileversion-so-npm-uses-a-specific)
```
# vi Dockerfile
FROM node:16.8.0

# docker build --tag node-docker .
Sending build context to Docker daemon   13.3MB
Step 1/7 : FROM node:16.8.0
16.8.0: Pulling from library/node
8f04e8168e38: Pull complete
82e5f66f5d0e: Pull complete
c1c8f1c77d66: Pull complete
5095cab27771: Pull complete
ea7fe362a971: Pull complete
9000ed6ad541: Pull complete
f64d13e9f3f2: Pull complete
b36e0273922e: Pull complete
48d4aea366a2: Pull complete
Digest: sha256:ba82c1fd24e2b735ca0e980f1d227e48b2debb641315c3e9ad72d220a5a534e4
Status: Downloaded newer image for node:16.8.0
 ---> 5253bf937d3e
Step 2/7 : WORKDIR /app
 ---> Running in 9ff685332c4a
Removing intermediate container 9ff685332c4a
 ---> aa35f1f67cf1
Step 3/7 : COPY package.json package.json
 ---> 3c6eeb180926
Step 4/7 : COPY package-lock.json package-lock.json
 ---> e2aaf929d427
Step 5/7 : RUN npm install
 ---> Running in 752b76af1590

added 118 packages, and audited 119 packages in 6s

7 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
npm notice
npm notice New major version of npm available! 7.21.0 -> 8.9.0
npm notice Changelog: <https://github.com/npm/cli/releases/tag/v8.9.0>
npm notice Run `npm install -g npm@8.9.0` to update!
npm notice
Removing intermediate container 752b76af1590
 ---> 1006bb48f908
Step 6/7 : COPY . .
 ---> 0ea303d6c072
Step 7/7 : CMD [ "node", "server.js" ]
 ---> Running in 61689261f971
Removing intermediate container 61689261f971
 ---> 14c8d0e75b75
Successfully built 14c8d0e75b75
Successfully tagged node-docker:latest

# npm --version
7.21.0
```
* [Docker Compose NodeJs MongoDB](https://www.docker.com/blog/getting-started-with-docker-using-node-part-ii/)