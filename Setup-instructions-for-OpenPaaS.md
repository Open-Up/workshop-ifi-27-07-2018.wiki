# Setup instructions for OpenPaaS

## Preparation

### [Docker](https://www.docker.com/)
​
Follow documentation [here](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/) to install docker.

### [Docker compose](https://docs.docker.com/compose/install/)

### [Git](https://git-scm.com/)

## Run OpenPaaS at development mode using docker-compose

1. Clone OpenPaaS source code
```bash
git clone https://ci.linagora.com/linagora/lgs/openpaas/esn.git
```

2. Run OpenPaaS

Go to source code folder and run:

```bash
ESN_HOST=172.17.0.1 ESN_PATH=$PWD PROVISION=true docker-compose -f docker/dockerfiles/dev/docker-compose.yml up
```

3. Connect to address http://locahost:8080 on your browser.