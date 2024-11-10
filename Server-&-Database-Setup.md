## Tutorial
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/v0gLqgpe0xE/0.jpg)](https://www.youtube.com/watch?v=v0gLqgpe0xE)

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

- **`ENV:`** this determines the environment in which your application is executing in, by default it is set to local.

- **`DB_NAME:`** the name of your database.

- **`DB_HOST:`** the hostname.

- **`DB_PORT:`** the port your database is running on (3306 is default for MySQL).

- **`DB_USER:`** the database user. Default is root for local.

- **`DB_PASSWORD:`** the database password. Default is an empty field for local.

<br />

## Database Setup
For our current database implementation, we have adopted [MariaDB](https://mariadb.org/) with [MikroORM](https://mikro-orm.io/). We have chosen to migrate to this database for faster concurrency and transactions.

<br>

1. To begin, download and install [XAMPP](https://www.apachefriends.org/) for your operating system.

2. Next, start both **Apache** and **MySQL**, then click on **Admin** for MySQL, this should launch phpMyAdmin in your web browser.

3. Click on 'New' in the top-left, and for your Database name put in bym. Then click the 'Create' button.

4. Next, run the following commands within your `./server` directory of the project:

```bash
npm run db:init
```
This command should generate a `database` folder with a Migration and snapshot file, located at `server/src/database`
<br>
<br>
<br>

### _Optional for nicer viewing of data_
1. Download a SQL editor and database management tool of your preference, we like to use [Beekeeper Studio](https://www.beekeeperstudio.io/).

    - New Connection > Select a connection type > MariaDB

    - Input the following credentials:<br>

      `Connection Type:` MariaDB

      `Connection Mode:` Host & Port

      `Host:` localhost

      `User:` root

      `Password:` _(Please leave this blank)_

      `Default Database:` bym

    - You can provide a 'Connection Name' and you should now be able to connect successfully.

    - Once connected, you should see the tables on the left-hand side. Right click on a table > View Data. If you have not run the game yet at this point, it should have no data.

    - Finally, start the server, run the game and once loaded, refresh the database to see populated data within the tables, example:

![Image](https://i.imgur.com/0paWUeT.png)
