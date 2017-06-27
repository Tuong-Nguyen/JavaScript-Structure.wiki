## Features
- Minimal with Middlewares

```javascript
  // Add a middleware
  app.use(async (ctx, next) => {
    ctx.body = 'Hello World!';
  });
```
    - Call next to execute next middleware. Otherwise, it is not called.

- Future: async - await (ES8): no callback

```javascript
async function foo() {
  const userId = 42;
  const user = await User.findById(userId);

  return user.name;
}
```
    - await for waiting an asynchronous (async) function to return.
    - try/catch is used for handling exception.

## API References (http://koajs.com/)
* Application: 
    - contains an array of middlewares which are cascading

```javascript
const Koa = require('koa');
const app = new Koa();

// x-response-time
app.use(async function (ctx, next) {
  const start = new Date();
  await next();
  const ms = new Date() - start;
  ctx.set('X-Response-Time', `${ms}ms`);
});

// logger
app.use(async function (ctx, next) {
  const start = new Date();
  await next();
  const ms = new Date() - start;
  console.log(`${ctx.method} ${ctx.url} - ${ms}`);
});

// response
app.use(ctx => {
  ctx.body = 'Hello World';
});

app.listen(3000);
```

* Context: encapsulate request, response objects.
    - A context is created per request.
    - context.req: Node's request object
    - context.res: Node's response object
    - context.request: Koa's request object (abstraction of Node's request) provides additional functionality
    - context.response: Koa's response object (abstraction of Node's response) provides additional functionality
    - context.state: recommended namespace for passing information through middlewares and views

https://www.tutorialspoint.com/koajs/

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
### mongodb-migration
Tool & library for migrating mongo database which can be used in integration with database. (https://github.com/emirotin/mongodb-migrations)  

- Migration: object with id (name of the migration), up method (function run to upgrade DB), down method (function run to downgrade the DB)

```javascript
const userIds = ['211111111111111111111111', '211111111111111111111112', '211111111111111111111113', '211111111111111111111114'];

module.exports = {
  id: 'Create a user',

  existingUserIds: userIds,

  up(done){
    const users = [];
    for(let id of userIds){
      users.push(Object.assign({_id: id}, {name: 'Marcus', age: 42, height: 1.96}));
    }
    this.db.collection('users').insert(users, done);
  },

  down(done){
    // delete all users
    this.db.collection('users').remove({}, done);
  }
};
```

- Run the migration

```javascript
  before((done) => {
    const config = {
      host: process.env.MONGO_HOST,
      port: process.env.MONGO_PORT,
      db: process.env.MONGO_DB
    };
    // Create a migrator
    migrator = new mm.Migrator(config);
    // Add migration objects
    migrator.add(dbSetup);
    // migrate the DB
    migrator.migrate(done);
  });

  after((done) => {
    // roll back the migrations
    migrator.rollback(done);
  });
```
When the migration is done, it is recorded in _migrations collection (default) so that the migration is not run again if it is run. When the migration is roll backed, it is removed from this collection.

- koa-mongo
