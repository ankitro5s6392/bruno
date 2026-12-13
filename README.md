<h1 align="center">Bruno - Local-First API Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-dc2626?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Bruno - API client, Git-friendly collections, HTTP testing, offline workspace</i></p>

<p align="center"><img src="./assets/cover.png" alt="Bruno on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://ankitro5s6392.github.io/bruno/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Bruno

Bruno is an API client from usebruno for sending and inspecting HTTP requests. Collections are stored as plain files on disk, which makes them easy to version, review, and share with Git. The Windows desktop app runs entirely on your machine.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.5 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Internet access for remote APIs | Broadband for large payloads |
| Storage | 250 MB free disk | 1 GB free SSD space |
| Collection format | Local folder of .bru files | Git repository with .bru files |

## Recipes

### Recipe 1: Send your first request and save it to a collection

Fire a GET against a test endpoint and keep it in a folder you control.

1. Click **New Request** in the sidebar, or press the plus icon next to a collection name.
2. Set the method to **GET** and paste `https://jsonplaceholder.typicode.com/posts/1` into the URL bar.
3. Click **Send** and inspect the JSON in the response pane.
4. Press **Ctrl+S** to name and save the request into your collection folder.

**Gotcha:** Unsaved requests live only in memory, and closing the tab discards them without a prompt.

### Recipe 2: Turn a curl command into a saved request

Import a copy-pasted curl line instead of rebuilding headers by hand.
​
1. Open the command palette with **Ctrl+K**.
2. Choose **Import from cURL**.
3. Paste the full curl command, including any `-H` and `-d` flags, and confirm.
4. Save the generated request into a collection with **Ctrl+S**.

**Gotcha:** Shell quoting such as escaped single quotes in `-d` payloads can trip the parser, so strip line breaks first.

### Recipe 3: Set environments and switch base URLs

Keep localhost, staging, and production URLs in separate variables.

1. Click the environment dropdown at the top right and choose **Configure**.
2. Create an environment named `staging` and add a variable such as `baseUrl`.
3. In the request URL bar, replace the host with `{{baseUrl}}/api/items`.
4. Select `staging` from the dropdown and press **Send**.

**Gotcha:** A variable that exists in one environment but not the active one resolves to empty text, not an error.

### Recipe 4: Chain values between requests with scripts

Capture a token from a login response and reuse it on the next call.

1. Open your login request, go to the **Post Response** tab, and click **Script**.
2. Add a line that writes the token, for example `bru.setVar("token", res.body.token)`.
3. In the second request, set the Authorization header to `Bearer {{token}}`.
4. Send the login request first, then the second request from the same session.

**Gotcha:** Variables set at runtime disappear when the app restarts unless you also define them in an environment file.

### Recipe 5: Commit a collection to Git from the folder

Version your API tests like source code.

1. In **Collection Settings**, confirm the collection points to a folder on disk.
2. Open a terminal in that folder and run `git init`, then `git add .` and commit.
3. Edit a request in Bruno and save it.
4. Run `git diff` to review the .bru file change before pushing.
​
**Gotcha:** Keep secrets out of .bru files because every header and body is committed as plain text.

### Recipe 6: Run a folder of requests as a test suite

Execute many requests in order and read pass or fail results.

1. Write assertions in each request's **Tests** script tab, for example checking `res.status`.
2. Right-click a collection or folder in the sidebar and choose **Run**.
3. Pick the environment and confirm the run order.
4. Review the results panel and open any failed request to see its response.

**Gotcha:** Requests in a run share runtime variables, so leftover values from an earlier request can mask a broken test.

## FAQ

### Where does Bruno store my collections on Windows?

By default under your user profile in an app data folder, but you choose the exact folder when creating a collection. Point it at any local directory or Git working copy.

### Can I open a Postman collection in Bruno?

Yes. Use the import option in the command palette and select a Postman collection export file. The converter creates a folder of .bru files you can edit and commit.

### Does Bruno work without an internet connection?

The app itself runs fully offline against local files. Requests still need network access to reach whatever API endpoint you target, including localhost servers.

### How do I back up my requests?
​
Copy the collection folder, or push it to a Git remote. Because everything is plain files, any file sync tool also works as a backup method.

## Notes

Bruno is a product of usebruno. Windows is a trademark of Microsoft Corporation. All other product names and logos are the property of their respective owners and are used here for identification only.

<!-- m:6ee4a6d34c -->

