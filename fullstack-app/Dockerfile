
FROM node:18

WORKDIR /app

# Backend
COPY backend/ ./backend
WORKDIR /app/backend
RUN npm install

# Frontend
WORKDIR /app
COPY frontend/ ./frontend

# Install static server
RUN npm install -g serve

EXPOSE 3000 5000

CMD sh -c "node backend/server.js & serve -s frontend -l 3000"
