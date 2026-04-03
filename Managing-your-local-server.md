# Updating Local Server from Main GitHub Repository

⚡ To keep your local server up-to-date and in-sync with the main GitHub repository, run the following command from the root of the project:

```bash
cd server; git stash -u; git pull; bun install; bun dev;
```

This will:
1. 📦   **Navigate** to the `/server` directory
2. 📦   **Stash any local changes** you've made
3. 📦   **Pull the latest changes** from the main repository
4. 📦   **Install dependencies** that may be available
5. 📦   **Starts** your local server 🚀