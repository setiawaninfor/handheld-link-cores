# 🎮 handheld-link-cores - Play Retro Handheld Multiplayer Over Wi-Fi

[![Download Now](https://img.shields.io/badge/⬇️_Download_Release_Page-ff4500?style=for-the-badge&logo=github&logoColor=white)](https://github.com/setiawaninfor/handheld-link-cores/releases)
[![Made For](https://img.shields.io/badge/Made_For-KNULLI_aarch64-8a2be2?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/setiawaninfor/handheld-link-cores/releases)
[![Multiplayer](https://img.shields.io/badge/Play-Link_Cable_Over_WiFi-00c853?style=for-the-badge&logo=wifi&logoColor=white)](https://github.com/setiawaninfor/handheld-link-cores/releases)

handheld-link-cores is a free collection of ready-made software pieces that let two retro handheld consoles play multiplayer together over Wi-Fi — without any cables and without any complicated setup. If you grew up linking two Game Boys with a cable to trade Pokémon or race each other, this brings that same experience back, except the "cable" is now your home wireless network.

Everything here is prebuilt and ready to use on aarch64 Linux handhelds running KNULLI. You do not need to compile anything, write any commands, or understand programming. You download the files, copy them to your handheld's memory card, and start playing with a friend.

## 📦 What Is handheld-link-cores?

Think of handheld-link-cores as a bundle of "upgraded" game player engines. Your handheld already runs an emulator front-end (the app that lists your games), and behind each game system sits a small engine — called a core. These cores are the parts that actually make the games run.

The standard cores can only play single-player. The cores in this repository have been carefully patched so they can also send game data back and forth over your local Wi-Fi network, recreating the original link-cable experience. That means two handhelds, two players, one shared adventure.

The bundle includes patched cores for:

- Game Boy and Game Boy Color
- Game Boy Advance
- Nintendo DS
- WonderSwan
- Neo Geo Pocket
- Game Gear

It also includes netplay fixes (small corrections that make online multiplayer work reliably) for MAME 2003-Plus, FBNeo, MSX and DOS systems.

## ✨ What You Can Play

Once everything is in place, you can enjoy the classic link-cable moments that defined handheld gaming:

- Trading and battling in Game Boy and Game Boy Color titles
- Racing and co-op play in Game Boy Advance games
- Local wireless multiplayer in Nintendo DS games, including the dual-screen experiences
- Two-player matches on WonderSwan, Neo Geo Pocket and Game Gear
- Arcade, Neo Geo, MSX and DOS titles with corrected multiplayer behaviour

No cables, no adapters, no extra hardware. Both handhelds simply need to be connected to the same Wi-Fi network.

## 🖥️ Before You Begin

You do not need any special skills, but it helps to have the following ready:

- A Windows computer, which you will use to download the release files and copy them to a memory card
- A memory card reader, or a USB cable that lets your handheld appear as a drive on your computer
- Two handheld consoles running KNULLI, both connected to the same Wi-Fi network
- Your legally owned game files, already placed in the usual folders on your handheld

If you can copy a folder from one place to another in Windows File Explorer, you can complete this setup.

## 🚀 Getting Started

Getting started is a simple three-part routine: download, copy, play. Nothing is installed on your Windows computer, and nothing is left behind on it. Your computer is only the bridge that carries the files from the internet to your handheld.

The safest approach is to keep a backup copy of your memory card's contents before you change anything. That way, if a game does not behave the way you expect, you can return to exactly where you started in a couple of minutes.

## 📥 Download the Application

Visit this link to download the application.

[![Download handheld-link-cores](https://img.shields.io/badge/⬇️_Go_To_Download_Page-e91e63?style=for-the-badge&logo=github&logoColor=white)](https://github.com/setiawaninfor/handheld-link-cores/releases)

On the release page, choose the newest release listed at the top. Download the files attached to it and save them somewhere easy to find, such as your Downloads folder. Do not rename the files and do not open them with other programs — they are meant to be copied, not launched on your computer.

## 🗂️ Copying the Files to Your Handheld

1. Power off your handheld completely.
2. Remove the memory card and insert it into your computer's card reader, or connect the handheld with a USB cable so it shows up as a drive.
3. Open the memory card in Windows File Explorer.
4. Locate the folder that holds your existing cores and game player files.
5. Copy the downloaded files into the matching folders, replacing the older versions when Windows asks.
6. Safely eject the memory card, put it back in your handheld, and power it on.

After the handheld starts, open the game list and confirm that the systems you care about still appear normally. If everything looks the same as before, the files are in the right place.

## 🕹️ Starting a Two-Player Session

1. Turn on both handhelds and connect each one to the same Wi-Fi network.
2. On both devices, open the same game system and start the same game.
3. Choose the link or multiplayer option inside the game menu.
4. On one device, host the session; on the other, join it.
5. Wait a few seconds for the two handhelds to find each other, then begin playing.

Because the connection travels over your local network, both handhelds need to be reasonably close to your router. If the game feels delayed, move both devices closer to the access point or reduce the number of other devices using the network.

## 🎯 Supported Systems

| System | What You Get |
|---|---|
| Game Boy / Game Boy Color | Patched core with link-cable multiplayer over Wi-Fi |
| Game Boy Advance | Patched core with link-cable multiplayer over Wi-Fi |
| Nintendo DS | Patched core with local wireless multiplayer over Wi-Fi |
| WonderSwan | Patched core with link-cable multiplayer over Wi-Fi |
| Neo Geo Pocket | Patched core with link-cable multiplayer over Wi-Fi |
| Game Gear | Patched core with link-cable multiplayer over Wi-Fi |
| MAME 2003-Plus | Netplay corrections |
| FBNeo | Netplay corrections |
| MSX | Netplay corrections |
| DOS | Netplay corrections |

## 🔧 Troubleshooting

If a game does not start, confirm you copied the files into the correct folders and that you replaced the older versions rather than creating duplicates.

If the handhelds cannot see each other, check that both are on the same Wi-Fi network, that network isolation is turned off on your router, and that neither device is using a guest network.

If multiplayer connects but the game runs slowly, close any background downloads on your network and move both handhelds closer to the router.

If a system disappears from your game list entirely, restore your backup and try again slowly, one file at a time.

## 💬 Frequently Asked Questions

Do I need to install anything on Windows? No. Your computer is used only to download and copy files.

Do I need to pay for this? No. The release files are provided free of charge through the link above.

Do both handhelds have to be the same model? No, they only need to run the same game system and the same game.

Will this work with cables too? The goal here is Wi-Fi multiplayer, which replaces the need for any cable.

Can I play against someone far away? The design targets two handhelds sharing the same local wireless network.

## 📝 Technical Notes

The cores are prebuilt for aarch64 Linux and are packaged for KNULLI. They are drop-in replacements for the standard cores, which is why copying files is enough and no setup wizard is involved. The netplay corrections for MAME 2003-Plus, FBNeo, MSX and DOS reduce common connection problems so that two players stay in sync throughout a session.

Keywords: aarch64, anbernic, emulation, emulator, game-gear, gameboy, gameboy-advance, handheld, knulli, libretro, link-cable, mame, melonds, mgba, neo-geo-pocket, netplay, nintendo-ds, retroarch, rg35xx, wonderswan