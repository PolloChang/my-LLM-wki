

* call gemini

```bash
C:\var\node\env.bat
gemini
```

* 更新知識庫

```bash
I just added a new source to the raw folder. Please read it and update the wiki.
```


* Linting

```bash
Please lint the wiki.
```

* convert word to markdown

```bash
$pandoc = "C:\var\pandoc-3.9.0.2\pandoc.exe"
Get-ChildItem -Filter *.docx | ForEach-Object {
    $outputName = $_.FullName -replace '\.docx$', '.md'
    & $pandoc $_.FullName -o $outputName --extract-media="."
}
```


```bash
Bootstrap files:
   CLAUDE.md       → Claude Code
   GEMINI.md       → Gemini / Antigravity
   AGENTS.md       → Codex, OpenClaw, OpenCode, Droid
   .hermes.md      → Hermes
   .cursor/rules/  → Cursor
   .windsurf/rules/ → Windsurf
   .github/copilot-instructions.md → GitHub Copilot

 Next steps:
   1. Open this project in your agent
   2. Say: "Set up my wiki"

 From any other project:
   /wiki-update    → sync knowledge into your vault
   /wiki-query    → ask questions against your wiki
```

## Referance

* [obsidian-wiki](https://github.com/Ar9av/obsidian-wiki)
* https://youtu.be/yYSTsKo8moU?si=C-0uiWEEFpPo2kDe


```bash
{
	"addToCommand": true,
	"addToContextMenu": true,
	"createInstanceNearExistingOnes": true,
	"errorNoticeTimeout": 0,
	"exposeInternalModules": true,
	"focusOnNewInstance": true,
	"hideStatusBar": "focused",
	"interceptLogging": true,
	"language": "",
	"macOSOptionKeyPassthrough": true,
	"newInstanceBehavior": "newHorizontalSplit",
	"noticeTimeout": 5,
	"openChangelogOnUpdate": true,
	"pinNewInstance": true,
	"preferredRenderer": "webgl",
	"profiles": {
		"darwinExternalDefault": {
			"args": [
				"\"$PWD\""
			],
			"executable": "/System/Applications/Utilities/Terminal.app/Contents/macOS/Terminal",
			"followTheme": true,
			"name": "",
			"platforms": {
				"darwin": true
			},
			"restoreHistory": false,
			"rightClickAction": "copyPaste",
			"successExitCodes": [
				"0",
				"SIGINT",
				"SIGTERM"
			],
			"terminalOptions": {
				"documentOverride": null
			},
			"type": "external"
		},
		"darwinIntegratedDefault": {
			"args": [
				"--login"
			],
			"executable": "/bin/zsh",
			"followTheme": true,
			"name": "",
			"platforms": {
				"darwin": true
			},
			"pythonExecutable": "python3",
			"restoreHistory": false,
			"rightClickAction": "copyPaste",
			"successExitCodes": [
				"0",
				"SIGINT",
				"SIGTERM"
			],
			"terminalOptions": {
				"documentOverride": null
			},
			"type": "integrated",
			"useWin32Conhost": true
		},
		"developerConsole": {
			"followTheme": true,
			"name": "",
			"restoreHistory": false,
			"rightClickAction": "copyPaste",
			"successExitCodes": [
				"0",
				"SIGINT",
				"SIGTERM"
			],
			"terminalOptions": {
				"documentOverride": null
			},
			"type": "developerConsole"
		},
		"linuxExternalDefault": {
			"args": [],
			"executable": "xterm",
			"followTheme": true,
			"name": "",
			"platforms": {
				"linux": true
			},
			"restoreHistory": false,
			"rightClickAction": "copyPaste",
			"successExitCodes": [
				"0",
				"SIGINT",
				"SIGTERM"
			],
			"terminalOptions": {
				"documentOverride": null
			},
			"type": "external"
		},
		"linuxIntegratedDefault": {
			"args": [],
			"executable": "/bin/zsh",
			"followTheme": true,
			"name": "",
			"platforms": {
				"linux": true
			},
			"pythonExecutable": "python3",
			"restoreHistory": false,
			"rightClickAction": "copyPaste",
			"successExitCodes": [
				"0",
				"SIGINT",
				"SIGTERM"
			],
			"terminalOptions": {
				"documentOverride": null
			},
			"type": "integrated",
			"useWin32Conhost": true
		},
		"win32ExternalDefault": {
			"args": [],
			"executable": "C:\\Windows\\System32\\cmd.exe",
			"followTheme": true,
			"name": "",
			"platforms": {
				"win32": true
			},
			"restoreHistory": false,
			"rightClickAction": "copyPaste",
			"successExitCodes": [
				"0",
				"SIGINT",
				"SIGTERM"
			],
			"terminalOptions": {
				"documentOverride": null
			},
			"type": "external"
		},
		"win32IntegratedDefault": {
			"args": [],
			"executable": "C:\\Windows\\System32\\cmd.exe",
			"followTheme": true,
			"name": "",
			"platforms": {
				"win32": true
			},
			"pythonExecutable": "python3",
			"restoreHistory": false,
			"rightClickAction": "copyPaste",
			"successExitCodes": [
				"0",
				"SIGINT",
				"SIGTERM"
			],
			"terminalOptions": {
				"documentOverride": null
			},
			"type": "integrated",
			"useWin32Conhost": true
		}
	},
	"defaultProfile": null,
	"terminalOptions": {
		"documentOverride": null
	}
}
```