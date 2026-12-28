<p align="center"><a href="https://github.com/babigly/heist-house-hq/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/banner-dark.svg"><img alt="Heist House HQ: the control room for a live Kick stream" src="docs/assets/readme/banner-light.svg" width="100%"></picture></a></p>

<p align="center">
  <b>Heist House HQ is the control room for a live Kick stream.</b><br>
  This page is where the studio downloads the program and where the program finds its updates.
</p>

<p align="center">
  <a href="https://github.com/babigly/heist-house-hq/releases/latest">Download the latest version</a> ·
  <a href="https://github.com/babigly/heist-house-hq/releases">All versions and what changed</a>
</p>

## New here? Start with these three steps

1. **Download** `Heist-House-HQ.exe` from the [latest version](https://github.com/babigly/heist-house-hq/releases/latest).
   It is the only file you need. Put it in a folder of its own: HQ keeps its settings and saved data next
   to it.
2. **Double-click it.** A window opens and stays open: that window is HQ. Your browser then opens the HQ
   panel. If it does not, go to `http://localhost:7171`.
3. **Practice.** HQ starts in practice mode, where every follow, sub and chat message is fake. Click around;
   you cannot break anything.

> [!TIP]
> Windows may say "Windows protected your PC" the first time, because the program has no paid
> signature. Click **More info**, then **Run anyway**. Only do this for a file you downloaded from this page.

> [!IMPORTANT]
> **Nothing reaches the real channel by accident.** HQ only acts on the real stream after you connect
> Kick **and** switch on **Live actions**.

## What it does

| Job | What you get |
|---|---|
| Show what happens on stream | Follows, subs, gifts and KICKs appear as alerts and goals on screen |
| Put graphics on the stream | Overlays (pictures that sit on top of the video) such as chat, a ticker and a crew wall |
| Run the show from one panel | A panel in your browser on the streaming PC, plus a phone remote |
| Rehearse safely | A built-in practice mode with fake events |
| Stay up to date | One click to update, with a check that the update really comes from HQ's maker |

## How updates work

HQ looks at this page for a newer version when you open the panel. When there is one, it asks you to
update. Click **Update now** and HQ swaps itself for the new version and opens again.

```mermaid
flowchart LR
  R["New version posted here"] --> C["HQ checks when the panel opens"]
  C --> S{"Signed with HQ's own key?"}
  S -->|Yes| U["You click Update now"]
  S -->|No| X["Refused"]
```

HQ only accepts an update that is signed with a key built into the program. A copied or tampered
download is refused, so a fake HQ cannot be slipped in.

Some updates are required: HQ asks you to update before it does anything else. Your settings and saved data
stay where they are.

## What is in each version

| File | What it is |
|---|---|
| `Heist-House-HQ.exe` | The program for a Windows PC. This is the one to download |
| `latest.json` | The signed list: the version number and the fingerprint (SHA-256) of each file |
| `latest.json.sig` | The signature that proves the list is real |
| `Heist-House-HQ-cloud.json.gz` | The same program packed for a copy of HQ that runs online. HQ fetches it by itself |

<details><summary><b>Good to know</b></summary>

- **Check a download yourself (optional).** In PowerShell, run
  `Get-FileHash .\Heist-House-HQ.exe -Algorithm SHA256` and compare the result with the `sha256` value
  in that version's `latest.json`. They must match (capital letters do not matter).
- **Keep the window open.** Closing the HQ window stops HQ.
- **Settings live next to the program** in a file called `config.env`. It can hold your keys, so keep it
  private and never share it.
- **To move HQ to another PC,** copy the whole folder: the program, `config.env` and the `data` folder.
- **Only downloads live here.** The program's source code is kept in a private repository.

</details>

## Who to ask

If HQ shows an error or an update fails, tell the person who gave you the program, and send them the
`hq-errors.log` file from HQ's `data` folder.
