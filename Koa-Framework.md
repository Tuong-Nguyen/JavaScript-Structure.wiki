## Features
- Minimal with Middlewares
- Future: async - await (ES8) - generators (yield co)

## API References
- context, next
- context.Request vs context.req
- context.Response vs context.res

## Libraries
- koa-router
- koa-parser

### dotenv: 
Define values in .env file and set them to process.env

- Define value in .env:
```
MONGO_HOST = '192.168.104.45'
MONGO_DB = 'koa-mongodb'
MONGO_PORT = 27017
```

- Use values by accessing: process.env.variable
```javascript
require('dotenv').config();

app.use(mongo({
    host: process.env.MONGO_HOST,
    port: process.env.MONGO_PORT,
    db: process.env.MONGO_DB,
    max: 100,
    min: 1
}));
```
- Load values from file:
```javascript
require('dotenv').config({path: `${__dirname}/.env`});
```
- mongodb-migration - koa-mongo