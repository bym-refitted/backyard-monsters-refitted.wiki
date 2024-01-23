## Server Setup
We are running a [Koa](https://koajs.com/) application using [Node.js](https://nodejs.org/en) with [TypeScript](https://www.youtube.com/watch?v=zQnBQ4tB3ZA).

1. Open a terminal inside the server directory: <code>cd server</code>

<br />

2. Install the required Node dependencies: <code>npm i</code>

<br />

3. Compile and run the application: <code>npm run serve</code>

<br />

If everything runs fine (without error), you can open the admin dashboard at http://localhost:3001

The default configuration will work fine but should you wish to modify it, the settings are in the `.env` file. The details for the variables and their respective values are as follows:
- **`PORT:`** is used to set your port on localhost, by default we use `3001`. Must be a number.

- **`SECRET_KEY:`** is a token used in accordance with JWT (JSON Web Token) which is used for token authentication. This is generated automatically on first run by the application but should you wish to generate the key manually, you would execute the command `node -p -e "crypto.randomBytes(32).toString('hex')"`. This will generate the token that will be used for signing the JWT. Is a 64 character string.

- **`SESSION_LIFETIME:`** is used to specify how long until a JWT is no longer valid. By default we use 30 days for production (30d), but this can be brought down for development purposes. Must be a number (seconds) or a string with a number followed by a time unit (Ex. 30m = 30 minutes, 30d = 30 days, 30 = 30 seconds) for details of all the variations, refer to https://www.npmjs.com/package/jsonwebtoken#jwtsignpayload-secretorprivatekey-options-callback

<br />

## Database Setup
For our current database implementation, we have adopted [SQLite](https://www.sqlite.org/index.html) with [MikroORM](https://mikro-orm.io/). 

We have chosen this approach as we would like to get to a point were it can be fully playable locally. By using this approach, it allows for the entire database to be stored as a single file on the disk. If and when the multiplayer portion of the game gets rebuilt, we will more than likely be switching to a better solution such as Postgres, MongoDB, MariaDB, etc.

<br>

1. To begin, run the following commands within your `./server` directory of the project:

```bash
npm run db:init
```
This command should generate a `database` folder with a Migration and snapshot file, and the database file itself, located at `server/src/database`

2. Download a SQL editor and database management tool of your preference, we like to use [Beekeeper Studio](https://www.beekeeperstudio.io/).

    - New Connection > Select a connection type > SQLite

    - When choosing a database file, select your `bym-db` file which should be in `server/src/database/bym-db`

    - You can provide a 'Connection Name' and you should now be able to connect successfully.

    - Once connected, you should see the tables on the left-hand side. Right click on a table > View Data. If you have not run the game yet at this point, it should have no data.

    - Finally, start the server, run the game and once loaded, refresh the database to see populated data within the tables, example:

![Image](https://i.imgur.com/0paWUeT.png)


Taking a backup:

We are using sqlite as our DB so to take a backup you can simply copy `bym-db` and rename it to `bym-db.bak`, `bym-db2.bak` etc. Whichever is names `bym-db` will be used as the currently active database