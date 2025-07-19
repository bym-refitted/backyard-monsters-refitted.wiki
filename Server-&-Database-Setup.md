## Tutorial
<a href="https://www.youtube.com/watch?v=DHnbft1AxIw">
  <img src="https://img.youtube.com/vi/DHnbft1AxIw/maxresdefault.jpg" alt="Watch the tutorial" width="600"/>
</a>

## Database Setup
For our current database, we have adopted [PostgreSQL](https://www.postgresql.org/) with [MikroORM](https://mikro-orm.io/). We migrated to PostgreSQL due to its advanced transaction handling, JSONB support, and strong consistency guarantees - making it ideal for scalable, high-performance applications.

<br>

1. To begin, download and install PostgreSQL from their [downloads page](https://www.postgresql.org/download/). We would highly recommend to allow the installer to also automatically download and install pgAdmin - it should do this by default.

2. During installation, you will be prompted to create a password for your postgres user, we would recommend setting this to `dev12345`, since this is the hardcoded default in our local `.env` file. If you wish to use a different password for local development, you will need to update the `.env` to reflect this.

3. Open pgAdmin, double-click on the 'Servers' dropdown, and create a database called `bym`

<br>

## Redis Setup
We are using Redis on our server to store user tokens, for efficient read/writes.

- To begin, download [redis-windows](https://github.com/redis-windows/redis-windows/releases), and select the `cygwin.zip` one (not the service)

- Once downloaded, extract the contents to a folder of your choice, preferably your Desktop.

- Open the folder and double-click (run) the `redis-server.exe` file. This will run the Redis service in the background.

<img src="https://github.com/user-attachments/assets/5c27941f-dcc6-4935-9342-4a3ffe51072c" alt="Redis" width="600"/>

<br>

## Server Setup
We are running a [Node.js](https://nodejs.org/en) web server with [Koa](https://koajs.com/) using [TypeScript](https://www.youtube.com/watch?v=zQnBQ4tB3ZA).

1. Open a terminal inside the server directory: <code>cd server</code>

<br />

2. Install the required Node dependencies: <code>npm i</code>

<br />

3. Next, run the following commands within your `./server` directory of the project:

```bash
npm run db:init
```
This will create all the associated database tables

4. Compile and run the application: <code>npm run serve</code>

<br />

If everything runs fine (without error), you can open the admin dashboard at http://localhost:3001

The default configuration will work fine but should you wish to modify it, the environment variables are located in the `.env` file.

<br />

## DBMS Setup
1. Download a SQL editor and database management tool of your preference, we like to use [Beekeeper Studio](https://www.beekeeperstudio.io/).

    - New Connection > Select a connection type > PostgreSQL

    - Input the following credentials:<br>

      `Connection Type:` PostreSQL

      `Connection Mode:` Host & Port

      `Host:` localhost

      `Port:` 5432

      `User:` postgres

      `Password:` dev12345 (or if you set it to something else)

      `Default Database:` bym

    - You can provide a 'Connection Name' and you should now be able to connect successfully.

    - Once connected, you should see the tables on the left-hand side. Right click on a table > View Data. If you have not run the game yet at this point, it should have no data.

    - Finally, start the server, run the game and once loaded, refresh the database to see populated data within the tables, example:

![image](https://github.com/user-attachments/assets/d2d2e00b-3b19-479a-8453-50e36b05781f)