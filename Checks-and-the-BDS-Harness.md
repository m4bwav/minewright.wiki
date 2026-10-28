The two scripts that do the work of [Static checks](Static-Checks) and [Live server tests](Live-Server-Tests), run for real on the example add-on, [given.jar](Given-Jar-Example). Both are standard-library Python 3.9+, print exactly one JSON object, and fail soft: a crash is reported inside the JSON. Every output below was printed on 2026-10-27 by minewright 0.1.0 on Windows 11 with Python 3.14.6, Node 24.18.0 and Bedrock Dedicated Server 1.26.60.6.

The commands run from the repository root, on a copy of the checkout (the verification program is in the repository, see [Development and release](Development-and-Release)). These values change from run to run and are masked: `<s>` (seconds), `<ms>` (test durations), `<time>` (console timestamps), `<port>`, `<id>` (the server's session id), `<tmp>` (the temporary instance), `<cache>` (the BDS cache folder), `<node>` (the folder holding `npx`) and `<demo>` (the copy of the checkout).

## mw_check.py

### Options

```console
$ python skills/minewright-checks/scripts/mw_check.py --help
Check a Minecraft Bedrock add-on without the game and print one JSON object.

Usage (from anywhere; stdlib only, Python 3.9+):
    python mw_check.py [project_dir] [--only a,b] [--skip a,b] [--mct | --mct-npx | --mct-bin PATH]

Packs are the folders under project_dir that hold a manifest.json (node_modules, dist and .git are
skipped). Checks, in order:
  json         every .json file in every pack parses (// and /* */ comments are stripped first, as
               Bedrock tolerates them)
  manifest     format_version 2, valid and unique UUIDs, version arrays, min_engine_version, module
               types, a script module's entry file exists, pack dependencies resolve inside the project,
               no beta script modules (warning)
  identifiers  one namespace for custom ids (warning otherwise), every behavior-pack entity has a
               resource-pack client entity, and client entities point at textures, geometry and render
               controllers that exist
  components   behavior-pack entities do not use components the game rejects at their format_version
               (minecraft:pushable at 1.26.10 and later)
  typescript   npx --no-install tsc --noEmit, when package.json and tsconfig.json exist
  lint         npx --no-install eslint ., when an ESLint config exists
  mct          Creator Tools (mct validate --json --force) on a temporary copy holding only the packs, with
               known false positives moved to "noise". --mct uses mct from node_modules or PATH; --mct-npx
               runs @minecraft/creator-tools through npx -y (a download); --mct-bin names the executable.
  test         npm test, when package.json has a real test script
Each check is "pass", "fail" or "skip" (with the reason). Exit 0 when nothing failed, 1 when a check
failed, 2 for a usage error or when no pack was found. It never raises: a crash is reported in the JSON.
Nothing is downloaded except with --mct-npx: npx runs with --no-install, so a missing tool is a skip.
$ echo $?
0
```

`--only` and `--skip` take a comma-separated list of the eight check names. `node_modules`, `dist`, `build`, `lib`, `__pycache__`, `.bds` and `.git` folders are skipped when packs are searched; the help text names only three of them.

### Before the build

A fresh checkout has no `node_modules` and no `behavior_pack/scripts/main.js` (both are in the example's `.gitignore`). The manifest check fails on the missing script entry, and the three Node checks are skips with their reason:

```console
$ python skills/minewright-checks/scripts/mw_check.py examples/given-jar
{
  "ok": false,
  "project": "given-jar",
  "checks": {
    "json": {
      "status": "pass",
      "errors": [],
      "warnings": [],
      "files": 10
    },
    "manifest": {
      "status": "fail",
      "errors": [
        "behavior_pack/manifest.json: script entry 'scripts/main.js' does not exist (build the TypeScript first?)"
      ],
      "warnings": [],
      "packs": [
        {
          "path": "behavior_pack",
          "kind": "behavior"
        },
        {
          "path": "resource_pack",
          "kind": "resource"
        }
      ]
    },
    "identifiers": {
      "status": "pass",
      "errors": [],
      "warnings": [],
      "namespaces": [
        "given_jar"
      ],
      "entities": [
        "given_jar:watcher"
      ],
      "client_entities": [
        "given_jar:watcher"
      ]
    },
    "components": {
      "status": "pass",
      "errors": [],
      "warnings": []
    },
    "typescript": {
      "status": "skip",
      "reason": "node_modules missing; run npm ci (or npm install) first"
    },
    "lint": {
      "status": "skip",
      "reason": "node_modules missing; run npm ci (or npm install) first"
    },
    "mct": {
      "status": "skip",
      "reason": "Creator Tools validation is opt-in; pass --mct, --mct-npx or --mct-bin"
    },
    "test": {
      "status": "skip",
      "reason": "node_modules missing; run npm ci (or npm install) first"
    }
  },
  "summary": {
    "pass": 3,
    "fail": 1,
    "skip": 4
  }
}
$ echo $?
1
```

### After `npm ci` and `npm run build`

In `examples/given-jar`:

<!-- snippets: skip (two npm commands; their output is not shown) -->
```sh
npm ci
npm run build
```

Then, from the repository root, seven checks pass and Creator Tools is skipped because it is opt-in. The `test` check runs the example's 40 unit tests through `npm test` and keeps the last 25 lines:

```console
$ python skills/minewright-checks/scripts/mw_check.py examples/given-jar
{
  "ok": true,
  "project": "given-jar",
  "checks": {
    "json": {
      "status": "pass",
      "errors": [],
      "warnings": [],
      "files": 10
    },
    "manifest": {
      "status": "pass",
      "errors": [],
      "warnings": [],
      "packs": [
        {
          "path": "behavior_pack",
          "kind": "behavior"
        },
        {
          "path": "resource_pack",
          "kind": "resource"
        }
      ]
    },
    "identifiers": {
      "status": "pass",
      "errors": [],
      "warnings": [],
      "namespaces": [
        "given_jar"
      ],
      "entities": [
        "given_jar:watcher"
      ],
      "client_entities": [
        "given_jar:watcher"
      ]
    },
    "components": {
      "status": "pass",
      "errors": [],
      "warnings": []
    },
    "typescript": {
      "status": "pass",
      "exit": 0,
      "seconds": <s>,
      "command": "<node>\npx.CMD --no-install tsc --noEmit",
      "output_tail": []
    },
    "lint": {
      "status": "pass",
      "exit": 0,
      "seconds": <s>,
      "command": "<node>\npx.CMD --no-install eslint .",
      "output_tail": []
    },
    "mct": {
      "status": "skip",
      "reason": "Creator Tools validation is opt-in; pass --mct, --mct-npx or --mct-bin"
    },
    "test": {
      "status": "pass",
      "exit": 0,
      "seconds": <s>,
      "command": "<node>\npm.CMD test --silent",
      "output_tail": [
        "\u25b6 HUD and status text",
        "  \u2714 formats time as m:ss (<ms>)",
        "  \u2714 tells each player what to do (<ms>)",
        "\u2714 HUD and status text (<ms>)",
        "\u25b6 save and load",
        "  \u2714 round-trips every field (<ms>)",
        "  \u2714 falls back to a fresh state on missing or broken data (<ms>)",
        "\u2714 save and load (<ms>)",
        "\u25b6 delivery zone",
        "  \u2714 counts items close to the watcher from any side (<ms>)",
        "  \u2714 counts items in its path ahead, not behind or off to the side (<ms>)",
        "\u2714 delivery zone (<ms>)",
        "\u25b6 who dropped it",
        "  \u2714 credits the nearest player whose count went down, not simply the nearest player (<ms>)",
        "  \u2714 returns null when nobody lost an item nearby (<ms>)",
        "  \u2714 snapshots remember the larger of the last two counts and settle after a credit (<ms>)",
        "\u2714 who dropped it (<ms>)",
        "\u2139 tests 40",
        "\u2139 suites 13",
        "\u2139 pass 40",
        "\u2139 fail 0",
        "\u2139 cancelled 0",
        "\u2139 skipped 0",
        "\u2139 todo 0",
        "\u2139 duration_ms <ms>"
      ]
    }
  },
  "summary": {
    "pass": 7,
    "fail": 0,
    "skip": 1
  }
}
$ echo $?
0
```

### Part of the checks

```console
$ python skills/minewright-checks/scripts/mw_check.py examples/given-jar --only manifest,identifiers,components
{
  "ok": true,
  "project": "given-jar",
  "checks": {
    "manifest": {
      "status": "pass",
      "errors": [],
      "warnings": [],
      "packs": [
        {
          "path": "behavior_pack",
          "kind": "behavior"
        },
        {
          "path": "resource_pack",
          "kind": "resource"
        }
      ]
    },
    "identifiers": {
      "status": "pass",
      "errors": [],
      "warnings": [],
      "namespaces": [
        "given_jar"
      ],
      "entities": [
        "given_jar:watcher"
      ],
      "client_entities": [
        "given_jar:watcher"
      ]
    },
    "components": {
      "status": "pass",
      "errors": [],
      "warnings": []
    }
  },
  "summary": {
    "pass": 3,
    "fail": 0,
    "skip": 0
  }
}
$ echo $?
0
```

### Not an add-on

A folder with no `manifest.json` under it is a usage error:

```console
$ python skills/minewright-checks/scripts/mw_check.py skills
{
  "ok": false,
  "project": "skills",
  "checks": {},
  "error": "no manifest.json under <demo>\skills; not a Bedrock add-on"
}
$ echo $?
2
```

### Exit codes

| Code | Meaning |
|---|---|
| 0 | no check failed (some may have been skipped) |
| 1 | at least one check failed |
| 2 | usage error, or no pack found |

## bds_run.py

### Options

```console
$ python skills/minewright-server/scripts/bds_run.py --help
usage: bds_run.py [-h] [--version VERSION] [--download] [--bds-dir BDS_DIR]
                  [--cmd CMD] [--cmd-file CMD_FILE] [--expect EXPECT]
                  [--wait WAIT] [--start-timeout START_TIMEOUT] [--port PORT]
                  [--level LEVEL] [--instance INSTANCE] [--keep] [--log LOG]
                  [--setup-only]
                  project

Run a Bedrock add-on on a throwaway Bedrock Dedicated Server (BDS) and print one JSON report.

positional arguments:
  project               add-on project folder (every folder under it with a
                        manifest.json is a pack)

options:
  -h, --help            show this help message and exit
  --version VERSION     BDS version to use (default 1.26.60.6)
  --download            download BDS into the user cache if it is missing (you
                        accept the Minecraft EULA)
  --bds-dir BDS_DIR     use an already extracted BDS folder instead of the
                        cache
  --cmd CMD             console command to send after start (repeatable)
  --cmd-file CMD_FILE   file with one console command per line
  --expect EXPECT       marker name that must report PASS (repeatable); the
                        run ends early when all are seen
  --wait WAIT           seconds to read markers after the commands (default
                        20)
  --start-timeout START_TIMEOUT
                        seconds to wait for startup (default 180)
  --port PORT           IPv4 port (default: a free one; IPv6 uses port+1)
  --level LEVEL         world folder name (default mwtest)
  --instance INSTANCE   instance folder to build (default: a new temporary
                        folder)
  --keep                keep the instance folder after the run
  --log LOG             also write the whole server console to this file
  --setup-only          build the instance and world, do not start the server

Prints one JSON object on stdout. Full notes: the docstring at the top of this file.
$ echo $?
0
```

### The example's self-test

With the example built and BDS 1.26.60.6 in the cache, one command starts a throwaway server with both packs, sends the self-test, reads all 11 markers and `DONE`, and stops the server. On success the report holds no console lines:

```console
$ python skills/minewright-server/scripts/bds_run.py examples/given-jar --cmd "scriptevent given_jar:selftest"
{
  "ok": true,
  "bds_version": "1.26.60.6",
  "project": "given-jar",
  "packs": [
    {
      "name": "given.jar",
      "kind": "behavior",
      "uuid": "f515e726-19fd-4443-87b7-4cf0d761b02b"
    },
    {
      "name": "given.jar",
      "kind": "resource",
      "uuid": "5c046fa8-4b5a-4a1e-8a08-ab2d8ce9e54f"
    }
  ],
  "bds_dir": "<cache>\1.26.60.6",
  "instance": null,
  "setup": {
    "world": "<tmp>\worlds\mwtest",
    "port": <port>,
    "packs": {
      "behavior": [
        {
          "pack_id": "f515e726-19fd-4443-87b7-4cf0d761b02b",
          "version": [
            0,
            1,
            0
          ]
        }
      ],
      "resource": [
        {
          "pack_id": "5c046fa8-4b5a-4a1e-8a08-ab2d8ce9e54f",
          "version": [
            0,
            1,
            0
          ]
        }
      ]
    },
    "permissions_added": []
  },
  "started": true,
  "startup_seconds": <s>,
  "started_line": "[<time> INFO] Server started.",
  "commands_sent": [
    "scriptevent given_jar:selftest"
  ],
  "markers": [
    {
      "result": "PASS",
      "name": "scripts_loaded",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "config_loads",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "commands_registered",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "custom_command_runs",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "tickingarea_loaded",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "sphere_spawns",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "entity_properties",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "one_sphere_per_world",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "item_delivery",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "teleport_phases_through_blocks",
      "detail": ""
    },
    {
      "result": "PASS",
      "name": "state_persists",
      "detail": ""
    }
  ],
  "errors": [],
  "stopped_cleanly": true,
  "lines": 83,
  "exit": 0,
  "seconds": <s>,
  "summary": {
    "pass": 11,
    "fail": 0,
    "missing": [],
    "errors": 0
  },
  "problems": []
}
$ echo $?
0
```

`packs` lists what went into the world. The `setup.packs` versions (`[0, 1, 0]`) are the manifests' header versions. `lines` counts the console lines read; `exit` is the server process's own exit code, and the `$?` below the report is the script's.

To see the console as well, add `--log console.txt`. The report is the same; the file holds every console line. Its scripting lines from the same run show the custom-command alias warning (expected), then one line per marker:

```console
$ grep -E "Scripting|Script event" console.txt
[<time> WARN] [Scripting] Custom Command alias [summon] already in use. Required to use full name [given_jar:summon].
[<time> INFO] Script event given_jar:selftest has been sent
[<time> WARN] [Scripting] [MWTEST] PASS scripts_loaded
[<time> WARN] [Scripting] [MWTEST] PASS config_loads
[<time> WARN] [Scripting] [MWTEST] PASS commands_registered
[<time> WARN] [Scripting] [MWTEST] PASS custom_command_runs
[<time> WARN] [Scripting] [MWTEST] PASS tickingarea_loaded
[<time> WARN] [Scripting] [MWTEST] PASS sphere_spawns
[<time> WARN] [Scripting] [MWTEST] PASS entity_properties
[<time> WARN] [Scripting] [MWTEST] PASS one_sphere_per_world
[<time> WARN] [Scripting] [MWTEST] PASS item_delivery
[<time> WARN] [Scripting] [MWTEST] PASS teleport_phases_through_blocks
[<time> WARN] [Scripting] [MWTEST] PASS state_persists
[<time> WARN] [Scripting] [MWTEST] DONE
```

### When the scripts never load

The same command on the unbuilt checkout. The server starts and lists the behavior pack, but the script bundle is missing, so no marker ever arrives and the run waits the full `--wait` (20 seconds) before it stops. Part of the report:

```text
  "started": true,
  "startup_seconds": <s>,
  "started_line": "[<time> INFO] Server started.",
  "commands_sent": [
    "scriptevent given_jar:selftest"
  ],
  "markers": [],
  "errors": [
    "[<time> ERROR] [Scripting] Plugin [given.jar - 0.1.0] - does not contain main file [main.js]."
  ],
  "stopped_cleanly": true,
  "lines": 47,
  "exit": 0,
  "seconds": <s>,
  "summary": {
    "pass": 0,
    "fail": 0,
    "missing": [],
    "errors": 1
  },
  "problems": [
    "no [MWTEST] PASS marker seen; did the add-on load and did the command reach it?",
    "1 script or content error line(s)"
  ],
```

The report goes on with `console_tail`, the last 60 console lines (47 in this run), so the error can be read in context. The exit code is 1.

### Nothing is downloaded without `--download`

A version that is not in the cache stops before anything starts:

```console
$ python skills/minewright-server/scripts/bds_run.py examples/given-jar --version 1.0.0.1 --cmd "scriptevent given_jar:selftest"
{
  "ok": false,
  "bds_version": "1.0.0.1",
  "project": "given-jar",
  "packs": [
    {
      "name": "given.jar",
      "kind": "behavior",
      "uuid": "f515e726-19fd-4443-87b7-4cf0d761b02b"
    },
    {
      "name": "given.jar",
      "kind": "resource",
      "uuid": "5c046fa8-4b5a-4a1e-8a08-ab2d8ce9e54f"
    }
  ],
  "error": "BDS 1.0.0.1 is not in the cache. Rerun with --download to fetch it from minecraft.net (that means you accept the Minecraft EULA), or pass --bds-dir.",
  "cache": "<cache>\1.0.0.1"
}
$ echo $?
2
```

### Exit codes

| Code | Meaning |
|---|---|
| 0 | started, at least one PASS, no FAIL, no missing `--expect`, no script error |
| 1 | the run failed |
| 2 | usage or setup error (no BDS in the cache, no pack, a bad option) |

## The repository's own tests

`python tests/test_scripts.py` ran 18 tests on 2026-10-27, all passing, including `test_fixture_on_real_bds`, which runs only where BDS is already cached. CI runs it on Linux, macOS and Windows with Python 3.9 and 3.14, where BDS is never cached, so that one test skips there.
