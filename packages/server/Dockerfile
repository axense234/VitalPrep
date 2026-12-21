FROM node:22
WORKDIR /usr/src/vitalprep-backend
COPY package*.json ./
RUN npm install --install-strategy=linked
COPY . .
EXPOSE 3000
EXPOSE 4000
CMD [ "npm", "dev" ]