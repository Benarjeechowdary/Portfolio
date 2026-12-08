# Project Requirements and Run Guide

This is a Next.js portfolio project. It does not require a Python environment or a database.

## Required software

- **Node.js 20.11 or newer**  
  Next.js 16 requires a modern Node.js release. Node.js 22 LTS is recommended.
- **npm 10.8.2 or newer**  
  npm is included with Node.js.
- **A modern web browser**
- **Git** (only needed to clone or update the repository)

The exact application package versions are listed in `package.json` and locked in `package-lock.json`.

## Windows installation

1. Install Node.js from <https://nodejs.org/>.
2. Close and reopen the terminal or VS Code after installation.
3. Verify the installation:

   ```powershell
   node --version
   npm --version
   ```

4. Open a terminal in this project directory:

   ```powershell
   cd "C:\Users\benar\Downloads\portfolio-main\portfolio-main"
   ```

## Install project packages

For this repository, use the lockfile so all versions remain consistent:

```powershell
npm ci
```

Use `npm install` instead only if package dependency changes are being made.

## Run in development mode

```powershell
npm run dev
```

Open <http://localhost:3000> in the browser. Stop the server with `Ctrl+C`.

If port 3000 is already occupied:

```powershell
npm run dev -- -p 3001
```

Then open <http://localhost:3001>.

## Run a production build locally

```powershell
npm run build
npm start
```

Open <http://localhost:3000>.

## Other useful commands

```powershell
npm run lint
npm run build
```

## Troubleshooting

- **`npm is not recognized`**: reinstall Node.js and reopen the terminal.
- **Dependency or lockfile errors**: delete `node_modules`, run `npm ci`, and try again.
- **Port already in use**: start the app on another port as shown above.
- **PowerShell blocks `npm.ps1`**: run the command with `npm.cmd` instead:

  ```powershell
  npm.cmd ci
  npm.cmd run dev
  ```
