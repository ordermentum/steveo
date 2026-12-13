FROM node:24
MAINTAINER Ordermentum <engineering@ordermentum.com>

WORKDIR /usr/src/app

COPY ./package.json ./yarn.lock* /usr/src/app/
RUN yarn

ADD . /usr/src/app

EXPOSE 4141

