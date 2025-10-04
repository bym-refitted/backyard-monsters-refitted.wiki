## Updating Local Server from Main GitHub Repository
In order to keep your local server up-to-date and in-sync with the main GitHub repository, there are two crucial components that you must be aware of: the server itself, and the database. This guide walks you through:

- **Pulling changes from the main GitHub repository**
- **Managing database migrations**

<br>

📦 Step 1: Stashing your local changes.
<br>
<br>
If you have made any custom changes to your local server, such as updating a file, then you will need to stash these changes before you can pull down the latest update. To stash your changes, run the following command:
```bash
git stash
```

<br>

📦 Step 2: Pulling down the latest changes.
<br>
<br>
Getting the latest changes from the GitHub repository should be as simple as running the following command in your terminal:
```bash
git pull
```
<br>

📦 Step 3: Updating the database.
<br>
<br>
The database does not necessarily get updated in every update, so therefore it is useful to check `server/src/database/migrations` to see if there are any new migration files that were not there before; nevertheless, you can run the following command to update your database:
```bash
npm run migration:up
```