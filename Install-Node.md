You need **Node.js 24 or newer** to build your add-on's TypeScript. The example add-on asks for Node 24 because its unit tests run `.ts` files straight through Node; Mojang's Creator Tools needs Node 22 or later. npm, which installs the add-on's packages, comes with Node.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
node --version
```

If it prints `v24` or any later version, skip to [Getting started](Getting-Started). If it prints an older version, or `'node' is not recognized` or `command not found`, install it below.

## Windows

1. Go to the official download page, <https://nodejs.org/en/download>, and download the Windows Installer (`.msi`) for the LTS version.
2. Run it and keep the default choices; leave **Add to PATH** on.
3. Close the terminal and open a new one.

Or with winget:

```sh
winget install --id OpenJS.NodeJS.LTS --exact
```

## macOS

Not tested on macOS; written from <https://nodejs.org/en/download>, read 2026-12-06. Download the macOS Installer (`.pkg`) for the LTS version and open it, or with Homebrew run `brew install node`.

## Linux

Not tested on Linux; written from <https://nodejs.org/en/download/package-manager>, read 2026-12-06. Distribution packages are often older than 24, so check `node --version` after installing. The official page lists current packages and the nvm route for each distribution.

## Check the install

```sh
node --version
npm --version
```

```text
v24.18.0
11.16.0
```

That is from Windows 11 on 2026-12-06. Any Node 24 or later works for the example add-on.

## If something goes wrong

- `'node' is not recognized` right after installing: open a new terminal, or restart the agent.
- More in [Troubleshooting](Troubleshooting).
