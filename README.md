<p align="center">
  <img src="docs/readme/banner.jpg" alt="FruitBasket + FruitBasket SDK: the Home and Apps pages on the iFruit phone in GTA VI" width="100%">
</p>

**A package manager for the iFruit phone in GTA VI.** Think Cydia, but on your in-game phone.

Install, update and remove apps and payloads from the phone. Works on a jailbroken PS5 and with the PC version of GTA VI [CNF | VODKA | LMB | etc].

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64 (PC)** | [FruitBasket-Setup-x64.exe](../../releases) | Run installer → launch FruitBasket |
| **Linux x64** | [FruitBasket-Linux-x64.run](../../releases) | `chmod +x` → run installer |

On PC, install FruitBasket with the Windows installer before starting the PC version of GTA VI. On PS5, send the payload before starting the game.

Browse apps in the Apps tab. Updates, FruitBasket's own included, show up in Installed.

You can install more than 8 apps! Up to 8 run at once, including FruitBasket. If an app says **Waiting**, go to **Installed**, pick a running app and press **Stop**. Its settings stay, and its icon stays on the home screen while there's room for it: opening it there starts it again, as **Start** in **Installed** does.

Using LeonidaLoader on PS5? If GTA VI won't start again after you close it, that comes from LeonidaLoader and ps5debug, not FruitBasket. Restarting the console clears it.

## Apps

- **ps5-mvfg (fork)**: my fork of Sword_PDF's ps5-mvfg
  frame generation, with a phone menu. Works alongside ViceTuner, VI-Patch and GTA6-FM. I will switch it to Sword's
  version once my changes are merged.
- **FruityMusic**: play Jellyfin, Plex or local music on the in-game radio.
- **PedSwitcher**: copy another ped's look onto Jason or Lucia.
- **Gully Bird**: flap a gull through the towers with Cross.
- **T3 Code** lets you chat, review pull requests and check usage from the phone.
- **Hello World** shares a counter between C and React Native.

<p align="center">
  <img src="docs/readme/apps/mvfg.jpg" alt="ps5-mvfg (fork): the Frame Gen page" width="24%">
  <img src="docs/readme/apps/fruitymusic.jpg" alt="FruityMusic: now playing" width="24%">
  <img src="docs/readme/apps/pedswitcher.jpg" alt="PedSwitcher" width="24%">
  <img src="docs/readme/apps/hello.jpg" alt="Hello World" width="24%">
</p>

My apps are in FruitBasket-repo.
To add other repos, put their URLs in `/data/fruitbasket/sources.txt`, one per line.

## License

GPL-3.0.

Not affiliated with Rockstar Games, Take-Two or Sony. GTA and iFruit are trademarks of Take-Two Interactive.
