FROM node:20
WORKDIR /usr/src/vitalprep-frontend
COPY package*.json ./
RUN npm install --install-strategy=linked
COPY . .
EXPOSE 3000
EXPOSE 4000
CMD [ "npm", "run","dev" ]