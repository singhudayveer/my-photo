FROM node:18

WORKDIR /app

COPY backend/ ./backend
WORKDIR /app/backend

RUN npm install

WORKDIR /app
COPY frontend/ ./frontend

# install simple static server
RUN npm install -g serve

EXPOSE 3000 5000

CMD sh -c "node backend/server.js & serve -s frontend -l 5000"
