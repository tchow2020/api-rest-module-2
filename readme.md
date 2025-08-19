Versão do node usado na api: 20.19.4

Comando para baixar o ts

pnpm i -D typescript

Comando para criar o arquivo tsconfig:

npx tsc --init

instalar os types do TS no node:

pnpm install -D @types/node

Comandos para executar nas migrations usando knex:

pnpm run knex -- migrate:make nome da migration

pnpm run knex -- migrate:rollback

pnpm run knex -- migrate:latest

pnpm run knex -- migrate:run

Após a aplicação feita e em estado de deploy, use esse comando para ver se a conversão está rodando o servidor:

node build/server.js

Opções de sites para Deploy com boa opção gratuíta:

Render.com, Fly.io, Railway.app

