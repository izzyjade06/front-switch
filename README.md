# front-switch

Log who is fronting in [PluralKit](https://pluralkit.me) from your Linux desktop, in a couple of key presses.

Bind it to a key (for example Super+Shift+F). A list of your system's members opens, with whoever is fronting now
already ticked. Tick everyone who's in front (more than one is a co-front) and press OK. If more than one is ticked,
it asks who is at the front: PluralKit treats the first member of a switch as the main fronter, the one Discord
autoproxy in front mode posts as. PluralKit records the switch, so anything that asks PluralKit follows it.

It's built from plain dialogs (zenity), made to be used with a screen reader and no mouse.

## What it needs

- `zenity`, `jq`, `curl`, `secret-tool` (libsecret) and a password store (GNOME Keyring, KWallet's Secret Service,
  oo7...), and `notify-send` for the "Now fronting" message.
- A PluralKit token: DM PluralKit `pk;token`. front-switch asks for it the first time and keeps it in your password
  store, never in a file. To change it, run front-switch again after PluralKit refuses the old one, or
  `secret-tool clear service pluralkit kind token`.

## Install

```sh
curl -fLo ~/.local/bin/front-switch https://raw.githubusercontent.com/izzyjade06/front-switch/main/front-switch
chmod +x ~/.local/bin/front-switch
```

Then bind `front-switch` to a key in your desktop's keyboard shortcuts.

## Announcing switches (optional)

Settings, then tick "Announce switches through Home Assistant" and give it a Home Assistant webhook address. After
each switch it sends `{"message": "Now fronting: ..."}` there. `home-assistant/automation.yaml` is an example
automation that reads it out on a speaker. Off by default; the address is kept in
`~/.config/front-switch/settings`.

## Issues and ideas

Open an issue.

Written with help from Claude (Anthropic's AI assistant).
