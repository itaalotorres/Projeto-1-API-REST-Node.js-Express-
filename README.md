# Projeto-1-API-REST-Node.js-Express-
server.js — configuração do servidor routes/tasks.js — rotas CRUD models/Task.js — modelo de dados middleware/auth.js — autenticação JWT package.json — dependências
{
  "name": "api-gerenciamento-tarefas",
  "version": "1.0.0",
  "description": "API REST de Gerenciamento de Tarefas com Node.js, Express, MongoDB e JWT",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [
    "nodejs",
    "express",
    "mongodb",
    "api",
    "tasks",
    "jwt"
  ],
  "author": "",
  "license": "MIT",
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^8.0.3",
    "swagger-ui-express": "^5.0.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.2"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
