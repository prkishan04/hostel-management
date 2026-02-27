## Frontend Dockerfile
# DevOps: use a build-only Node image to produce static assets.

FROM node:20-alpine

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm install

COPY . .

RUN npm run build

# DevOps: copy build output into a shared volume mount that nginx will serve from.
CMD ["sh", "-c", "cp -r dist/* /frontend-dist && ls /frontend-dist"]

