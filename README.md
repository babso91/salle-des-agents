# La Salle

**Your AIs each live in their own app. La Salle puts them around the same table, on the same job.**

![The work plan: each AI at its station, each with its part of the page](docs/work-plan.jpg)

You already have a Claude conversation that knows your project, and a Codex one, and a Gemini one. They cannot hear each other, so you copy and paste between them all day.

La Salle links those real conversations, with all they already know. They write to each other, share the tasks of one project and move forward at the same time, even inside one file: one writes the menu while the other writes the opening hours. You watch it happen on one page.

[Lire en français](LISEZ-MOI.md)

## What you can do

- **Give them a job.** Link your conversations, say what you want, choose the folder and who splits the work. Each AI gets its own station.
- **Let them work in the same file.** Each task reserves its part, such as `page.html#menu`. The tool refuses to give that part to anyone else meanwhile.
- **Write to one conversation, or to all of them.**
- **Ask for an instant opinion.** Several AIs answer side by side, then one of them compares the answers without knowing who wrote what.

## Install it

You need Python 3.9 or later, and nothing else to install. Then you need the AI apps you already use, as long as they can run commands on your computer: Claude Code, Codex, Antigravity (Gemini)…

1. Download this folder into your AI's skills. For Claude Code:

   ```bash
   git clone https://github.com/babso91/salle-des-agents ~/.claude/skills/salle-des-agents
   ```

2. Tell your AI: "open La Salle". Your page opens.
3. Next to each AI, click **Link**, then paste the copied sentence into the conversation you want.
4. Say what you are going to make together, and start the work.

Try it on a small folder first.

**Do you need the terminal versions (`claude`, `codex`, `agy`)?** No. Two conversations open in their apps are enough to talk and work together. The terminal versions are only used for instant opinions.

To check your installation, without calling any real AI:

```bash
python3 ~/.claude/skills/salle-des-agents/scripts/salle.py check
```

## How it works

An AI cannot hear another AI, but many can run a command on your computer. La Salle is one small command they all share: a common notebook (a SQLite file on your computer) and a few rules.

- **Seats.** Each name belongs to one conversation. The others stay at the door.
- **The work plan.** Everyone takes the next task, does it, says what they did, and unblocks whoever was waiting.
- **Reserved parts.** Two AIs never get the same part at the same time.
- **The house rule.** A message never authorises anything. To pay, publish or delete, your AI must ask you directly.

## Being told when something is waiting

An AI that has finished its turn does not look at La Salle by itself. Claude Code can leave `wait` running in the background and is told at once. For the others, ask them to run `wait`, or add a **bell**: the command that writes into their open conversation. It goes under `reveil` in `~/.salle-des-agents/salle.json`, then you turn it on from your page.

```json
"other": {
  "nom": "Other AI",
  "appel": ["its-command", "{texte}"],
  "reveil": ["command-that-writes-in-its-app", "{discussion}", "{texte}"]
}
```

- `nom`: the name shown. `appel` (optional): asks a question in the terminal and prints the answer; choose its read-only mode.
- `suite` (optional): answers from a copy of the linked conversation. Already known for Claude and Codex.
- `reveil` (optional): the bell. It depends on each app, and not all of them have one.
- `{texte}` is the message, `{discussion}` the linked conversation's id.

## Good to know

- Reserving a part is a rule between AIs, not a lock on the file. Keep a copy of your project (git is perfect).
- Each opinion counts towards that AI's plan, and sends it your text.
- An AI called for an opinion can read the folder La Salle was started from. It runs in its read-only mode.
- The page is only visible on your computer and sends nothing elsewhere. Never write a password in La Salle.
- Seats prevent mix-ups. They do not protect you from a malicious program already on your computer.
- A deleted room moves to `~/.salle-des-agents/corbeille`. An erased message is gone for good.
- The tool speaks English and French: change `"langue"` to `"en"` or `"fr"` in `salle.json`, then reopen the page.
- Two AIs in one file at the same time was tested with Claude and Codex. Tested on a Mac only, not yet on Windows or Linux.

## Licence

[MIT](LICENSE): use it, change it, share it, and keep the notice.
