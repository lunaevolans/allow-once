# Allow-Once — approve Claude's permission prompts with one keypress, without leaving your game

**Allow-Once** is a tiny Windows utility for people who run **Claude Code** (or
Claude Desktop) agents in the background. When Claude raises an **"Allow once"**
permission prompt, you approve it with a **single global hotkey** — the backtick
key `` ` `` by default — *without alt-tabbing, without clicking, and without your
game or full-screen app ever losing focus.*

Keep playing. Keep working. Keep watching. A prompt pops, you tap one key
without ever looking away, and your agent keeps moving. It's the fastest way
there is to clear an approval — and the only one that never breaks your focus or
pulls you out of full-screen.

---

## Why

Long autonomous agent runs are the whole appeal of Claude Code — you kick one
off and step away to do something that takes your full attention. The catch: even
with permission settings tuned, an **"Allow once"** prompt still shows up now and
then, and answering it normally means alt-tabbing out of your game or app, losing
focus, finding the window, clicking, and tabbing back.

Allow-Once collapses all of that into **one keypress from anywhere**. Game while
your code runs. Watch a movie while an agent refactors. Step away and stay in
flow. One download, no installer.

## Features

- **One global hotkey** — default `` ` `` (backtick); fully remappable, including
  modifier combos like `Ctrl+Alt+A`.
- **Focus-safe** — it approves the prompt *without* stealing focus from your
  foreground app, so borderless / windowed-fullscreen games never minimize.
- **Finds the waiting prompt across sessions** — if the prompt is in a background
  Claude session, it switches to it, approves, and switches back.
- **AUTO mode (optional, off by default)** — instead of pressing the key, let
  Allow-Once detect prompts and approve them automatically, hands-free. It clicks
  Allow *for* you, so only switch it on when you're happy for the run to proceed
  unattended (see [Two ways to approve](#two-ways-to-approve)).
- **System tray** — runs quietly in the tray with live status; pause anytime.
- **Fast** — a press lands in well under a quarter-second after warm-up.
- **No installer** — a single `.exe`. Nothing to set up.
- **Honest licensing** — a free 25-approval trial, then a one-time **$12** license.
  Keys are **device-locked** and validated **offline** — no account, no telemetry.

## Two ways to approve

Allow-Once does **not** auto-approve by default. You choose which mode you run:

- **Manual (default):** the prompt waits; you press the hotkey to approve it. You
  stay the one in the loop — you just answer instantly from anywhere, without
  leaving your game or losing focus.
- **AUTO mode (optional):** Allow-Once approves prompts on its own, with no
  keypress, until you switch it off. That's genuinely hands-free — and it means
  the permission prompt, which is a confirmation step, gets answered *without*
  you. Turn it on when you trust the run to proceed unattended; leave it off when
  you want to okay each action yourself.

## Screenshots

<!-- Add before publishing: a clean shot of the main window and one of the hotkey
     chip / AUTO mode. Drop PNGs into screenshots/ with these names. -->

![Allow-Once main window](screenshots/main.png)
![Change the hotkey](screenshots/hotkey.png)

## Download & run

1. Grab the latest **`Allow-Once.exe`** from the
   [**Releases**](https://github.com/lunaevolans/allow-once/releases/latest) page.
2. Double-click it. There is nothing to install.
3. Open Claude Code / Claude Desktop, and press `` ` `` whenever an **Allow once**
   prompt appears. Click the key chip in the window to pick a different hotkey.

**Requirements:** Windows 10 or 11, with Claude Desktop (or Claude Code in the
desktop app) running. Works great with borderless / windowed-fullscreen games.

### "Windows protected your PC" (SmartScreen)

The binary is **not code-signed** (a signing certificate is a recurring cost this
small tool doesn't carry yet), so Windows SmartScreen may warn on first run. That
warning means *"unsigned,"* not *"malicious."* To run it: **More info → Run anyway.**

If you'd rather verify the download first, check its SHA-256 against the value
below:

```
SHA-256 (Allow-Once.exe):
ea7bcd313aca0983f074287729101cb366de5353400c9fe90a5f54065f233358
```

```powershell
Get-FileHash .\Allow-Once.exe -Algorithm SHA256
```

## How it works (high level)

Allow-Once uses the Windows **UI Automation** accessibility layer to find the
Claude window's **"Allow once"** button and *invoke* it directly — the same way a
screen reader activates a control — which is why it never has to bring the window
to the foreground or move your mouse. The global hotkey is registered with
Windows so it reaches the app even while a full-screen game is focused; if no
prompt is waiting, your keypress passes straight through as a normal `` ` ``.

The source is kept private; this repository distributes the built binary only.

## Free trial & pricing

- **Free trial:** the first **25 approvals** work with no license, so you can
  confirm it does the job on your machine before paying.
- **Full license: $12**, one-time. No subscription. Pay once, use it forever on
  that device.
- Licenses are **device-locked** and checked **offline** — the app never phones
  home and collects nothing about you.

## How to buy / activate

1. Run the exe and use your free approvals. When they're up, the **purchase
   window** appears showing the current price, the payment addresses, and **your
   device ID**.
2. Pay the shown amount in **BTC, LTC, ETH, or USDT (ERC-20)** to the address in
   the app.
3. Send your **transaction ID** and **device ID** to **`Discord: lunaevolans`**.
   Because the addresses are shared, fulfillment is manual — this contact step is
   how your payment is matched to you.
4. You'll receive a **license key**. Paste it into the purchase window and click
   **Activate**. Done — it's unlocked on that device.

Crypto payments are final and non-refundable. A re-issue for a new or reinstalled
PC is available on request.

## Is this safe?

- It **reads and clicks one button** (the Claude permission prompt you chose to
  answer). It does not read your screen, log keystrokes, or send data anywhere.
- It is **unsigned**, so expect a SmartScreen prompt — verify the SHA-256 above
  if you want certainty about what you downloaded.
- It stores only a small license/trial record locally (in `%APPDATA%`); uninstall
  by deleting the exe and the `Allow-Once` folder there.
- **No claims of being uncrackable.** It's a convenience tool with a light
  license gate, nothing more.

## Keywords

Claude Code, Claude Desktop, permission prompt, Allow once, approve prompts,
global hotkey, background AI agent, agent approvals, AFK coding, multitask, game
while coding, keep focus, no alt-tab, borderless fullscreen, Windows developer
utility, productivity, one keypress, system tray, long-running agents, step away,
unattended coding.

## License

Proprietary. Copyright © 2026 **Mune**. "Allow-Once" is a trademark of Mune.
See [LICENSE](LICENSE). This is **not** open-source software; the repository
ships a prebuilt binary and does not include source code.
