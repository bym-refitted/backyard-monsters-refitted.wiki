# ‼️ THIS PAGE IS OUTDATED AND WILL BE UPDATED SOON ‼️

## Tutorial
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/v0gLqgpe0xE/0.jpg)](https://www.youtube.com/watch?v=v0gLqgpe0xE)

## Server Setup
We are running a [Node.js](https://nodejs.org/en) web server with [Koa](https://koajs.com/) using [TypeScript](https://www.youtube.com/watch?v=zQnBQ4tB3ZA).

1. Open a terminal inside the server directory: <code>cd server</code>

<br />

2. Install the required Node dependencies: <code>npm i</code>

<br />

3. Compile and run the application: <code>npm run serve</code>

<br />

If everything runs fine (without error), you can open the admin dashboard at http://localhost:3001

The default configuration will work fine but should you wish to modify it, the environment variables are located in the `.env` file.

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

## DBMS Setup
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

![image](https://github.com/user-attachments/assets/d2d2e00b-3b19-479a-8453-50e36b05781f)

<br>

## Redis Setup
We are using Redis on our server to store user tokens, for efficient read/writes.

- To begin, download [redis-windows](https://github.com/redis-windows/redis-windows/releases), and select the `cygwin.zip` one (not the service)

- Once downloaded, extract the contents to a folder of your choice, preferably your Desktop.

- Open the folder and double-click (run) the `redis-server.exe` file. This will run the Redis service in the background.

![image](https://github.com/user-attachments/assets/5c27941f-dcc6-4935-9342-4a3ffe51072c)