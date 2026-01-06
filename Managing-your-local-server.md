## Updating Local Server from Main GitHub Repository
In order to keep your local server up-to-date and in-sync with the main GitHub repository, there are two crucial components that you must be aware of: the server itself, and the database. This guide walks you through:

- **Stashing any changes you may have made**
- **Pulling changes from the main GitHub repository**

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