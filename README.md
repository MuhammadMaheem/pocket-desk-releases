# Install Pocket Desk

Each computer gets the laptop program, the phone gets the app. One phone can be paired with as many computers as you like.

| Newest version | For |
|---|---|
| [pocketdesk.apk](https://github.com/MuhammadMaheem/pocket-desk-releases/releases/latest/download/pocketdesk.apk) | Android 11 or newer |
| [PocketDesk-Setup.exe](https://github.com/MuhammadMaheem/pocket-desk-releases/releases/latest/download/PocketDesk-Setup.exe) | 64-bit Windows 10 and 11 |
| [pocketdesk-linux.tar.gz](https://github.com/MuhammadMaheem/pocket-desk-releases/releases/latest/download/pocketdesk-linux.tar.gz) | 64-bit Linux: Ubuntu's normal desktop from 24.04 on, and every desktop with X11 (Kali, Debian, Xfce, KDE, …) |

Version 0.2.0 and all newer ones work together. 0.1.0 does not connect to them.

- [The phone](#the-phone)
- [Kali Linux](#kali-linux)
- [Ubuntu](#ubuntu)
- [Windows](#windows)
- [Pair the phone with a computer](#pair-the-phone-with-a-computer)
- [Get a direct connection](#get-a-direct-connection)
- [Update](#update), [Remove](#remove), [When something doesn't work](#when-something-doesnt-work)

## The phone

1. Open this page in the phone's browser and tap [pocketdesk.apk](https://github.com/MuhammadMaheem/pocket-desk-releases/releases/latest/download/pocketdesk.apk).
2. Open the downloaded file. Android asks whether the browser may install apps: allow it, go back, tap **Install**.
3. If Play Protect warns that it doesn't know the app: **More details**, then **Install anyway**.

Or with a cable from a computer that has `adb`:

```bash
adb install -r pocketdesk.apk
```

## Kali Linux

Kali's normal Xfce desktop fits as it is.

1. Get what it needs. `zenity` asks you before a new phone gets in. The rest lets the graphics chip make the video:

   ```bash
   sudo apt install zenity ffmpeg
   ```

   On a computer with Intel graphics also this one. On Ubuntu the driver that is already there can't do it:

   ```bash
   sudo apt install intel-media-va-driver-non-free
   ```

2. Unpack and install. This needs no `sudo` and only writes to your home folder:

   ```bash
   tar xzf pocketdesk-linux.tar.gz
   ```

   ```bash
   ./pocketdesk/install-host.sh
   ```

It should say "Running. No device connected." From now on it starts by itself when you log in.

To see whether the graphics chip is used, run `pocketdesk bench`. After about 10 seconds it says `encoder: "graphics chip"` or `"processor"`. Both work, the processor just gets warmer. If the command isn't found, log out and in once.

## Ubuntu

**24.04, 26.04 and newer:** Ubuntu's normal desktop works as it is.

1. Install it with the same commands as on [Kali](#kali-linux).
2. **Sign out and in once.** Pocket Desk brings a small GNOME extension that tells it which window is in front, and GNOME only loads new ones at the start. Until then a phone can see the screen, point and press keys, but not send text or list windows.
3. Decide about the screen lock, see below. **Otherwise the phone is shut out a few minutes after you leave.**

**22.04:** its GNOME is too old for this. Sign out, click your name, choose **Ubuntu on Xorg** at the gear, sign in, then install it like on Kali.

### The screen lock

Ubuntu locks the screen after some minutes without anyone at it. While it is locked, GNOME lets no phone see or control anything, and it can't be unlocked from the phone. While a phone is connected, Pocket Desk keeps the screen from locking. Without a phone, Ubuntu's own setting counts:

- To reach the computer while you are away, open **Settings, Privacy & Security, Screen Lock** and turn off **Automatic Screen Lock**. The price: whoever stands at your computer can use it. So only do it where you trust everyone, such as at home.
- If you leave it on, you get in only while a phone stays connected, or until the lock comes.
- Closing the lid or **Sleep** on the phone ends the connection too. **Lock** on the phone asks twice, because afterwards someone has to unlock it at the computer.

### Good to know

- While a phone is connected, GNOME shows an orange sign at the top. A click on it on the computer cuts everyone off, like Ctrl+Alt+Shift+D, and keeps them out until you allow it again at the Pocket Desk icon or with `pocketdesk allow`. If you hit it from the phone by accident, the picture just comes back.
- Both of these need the extension, so they work after the first sign-in. Before that, use **Disconnect** at the icon or `pocketdesk disconnect`.
- When Ubuntu brings a new GNOME, GNOME switches off extensions that don't know it yet. This one knows versions 46 to 51. Then get a new release of Pocket Desk.
- Other desktops on Wayland, such as KDE's, can't be shown. Choose an X11 session there.

How well is it tested? Automatic tests run a hidden GNOME desktop, version 46 on Ubuntu 24.04 and version 51 on Kali: picture, pointer, keys, text in any language, clipboard, windows, two screens, enlarged screens, lock and cut-off. **Nobody has used it on a real Ubuntu computer yet**, and version 50 of 26.04 was not run at all. The real lock screen was not tested either.

On a busy computer GNOME 46 sometimes forgets to send a picture. Pocket Desk notices and asks for it again. The phone then shows the last change up to two seconds late.

## Windows

1. Get [PocketDesk-Setup.exe](https://github.com/MuhammadMaheem/pocket-desk-releases/releases/latest/download/PocketDesk-Setup.exe) and double-click it. Windows warns because no company vouches for the file: **More info**, then **Run anyway**.
2. Click **Install**. It needs no administrator.
3. If the firewall asks, allow **Private networks**. Without that, pairing may fail and the connection may be slower.

A window with a code opens, ready for the phone. Pocket Desk now starts by itself when you sign in. Its icon is next to the clock, maybe behind the small arrow there.

Good to know:

- "Super" on the phone is the Windows key.
- Windows lets no normal program unlock the computer, answer "Do you want to allow this app" questions, or type into programs that were started as administrator. So from afar these don't work, and the phone says so. For agents, use a normal terminal, not one opened with "Run as administrator".
- While it is plugged in, Pocket Desk keeps the computer awake. The screen may turn off and lock itself, though, and then you can't get back in from the phone. If you want to reach it all day, set Windows not to lock by itself, but only at home: anyone standing there could use it.
- The video is made by the processor, not the graphics chip, so it uses a bit more power than on Linux.

## Pair the phone with a computer

Both must be in the same home network, just for this once: the phone in the Wi-Fi, the computer in the same Wi-Fi or on its cable. Turn off a VPN on either of them while pairing.

1. On the computer: click the Pocket Desk icon next to the clock, **Pair a phone…**. Or use the menu: "Pocket Desk: pair a phone" on Linux, "Pocket Desk" in the Windows Start menu.
2. On the phone: open Pocket Desk, tap **Pair a computer** and point the camera at the code. It works once, for 2 minutes. Without a camera: `pocketdesk pair --text` in a terminal shows a link to type or paste into the phone.
3. Both screens show a number. If it is the same, press **Allow** on the computer. "Only let it watch" lets the phone see, but not touch.

Repeat it for every computer. From then on the phone finds them from anywhere, and shows which ones are online.

To cut everyone off at once, press **Ctrl+Alt+Shift+D** on the computer. Nobody gets in again until you allow it at the icon.

If you lose the phone, remove it on every computer:

| | |
|---|---|
| Linux | `pocketdesk devices`, then `pocketdesk remove "name"` |
| Windows | The same in the Command Prompt, but with `%LOCALAPPDATA%\Programs\PocketDesk\pocketdesk.exe` instead of `pocketdesk` |

## Get a direct connection

The word at the top of the phone's screen says which way it goes:

| | |
|---|---|
| Direct | Phone and computer talk to each other. At home that is as fast as your Wi-Fi, from outside as fast as your home's upload |
| Relay | They found no way to each other, so everything takes a detour through a free server abroad. That server only lets through about 400 kbit/s, **however fast your own internet is**. Text stays readable, but there are at most 3 pictures a second. Typing, voice and files work as usual |

Whether there is a direct way depends on the two networks. Many mobile networks and some offices make it hard. What helps, best first:

1. **Open a port at home.** In your router's settings, let **UDP port 47600** through to the computer (often called "port forwarding" or "virtual server"). With several computers this works for one of them. It only helps if your provider gives your home an address of its own; many don't, and then nothing changes. Only paired phones get in through that port, everyone else is turned away.
2. Turn off a VPN on the phone and on the computer.
3. Change between Wi-Fi and mobile data on the phone.

The app looks for a direct way all the time and changes to it by itself.

## Update

Pocket Desk looks once a day whether there is a new version and tells you. It never installs one without your click. Paired phones and settings stay.

| | |
|---|---|
| Computer | Click the Pocket Desk icon next to the clock, then **Update to …**. It is gone for a few seconds and comes back by itself. **Check for updates** in the same menu looks right now |
| Computer, from the phone | The same: click the icon, or run `pocketdesk update` in a terminal. The phone loses the connection for a few seconds |
| Phone | Tap the notice above your computers, then open the downloaded file and tap **Update** |

A computer only accepts files that the maker of Pocket Desk has signed. Android takes care of that on the phone.

To turn it off, click **Look for updates every day** in the icon's menu, or run `pocketdesk update off`. On the phone it is at the end of the settings. To look, Pocket Desk asks GitHub for one small file. Nothing about you or your computers is in that question.

Versions 0.1.0 and 0.2.0 can't do this yet. Install the newest one over them once, the same way as the first time.

## Remove

| | |
|---|---|
| Linux | `./pocketdesk/install-host.sh --uninstall` |
| Windows | Settings, Apps, **Pocket Desk**, Uninstall |
| Phone | Like any other app |

Files from the phone stay in `PocketDesk/Inbox` in your home folder. The paired phones stay in `~/.local/share/pocketdesk`, on Windows in `%LOCALAPPDATA%\PocketDesk`. Delete that folder as well to forget them.

## When something doesn't work

| What you see | What helps |
|---|---|
| The phone says the computer is offline | Is it on, awake, connected to the internet, and are you signed in? On Linux `pocketdesk status` says whether it runs |
| "Relay" at the top, and the picture only changes a few times a second | [Get a direct connection](#get-a-direct-connection) |
| It stutters, or you want to know why it is slow | Tap the bars at the top of the phone's screen. There you see ping, packet loss, speed and what helps |
| "Pairing only works at home" on the phone, though both are at home | Turn off VPNs on both. Don't use the guest Wi-Fi: it often keeps devices apart. On Windows, set the network to **Private** (Settings, Network & internet, your network) and allow Pocket Desk in the firewall. If you use Hyper-V with an external switch, Windows sees your network card as a virtual one, and Pocket Desk then doesn't count it as home: pair over another card, such as Wi-Fi |
| "The laptop is locked" at the top of the phone, no picture (Ubuntu) | GNOME shuts phones out while it is locked. [The screen lock](#the-screen-lock) says what you can do |
| "To send text, sign out and in on the laptop once" (Ubuntu) | Do that. If it still says so, open **Extensions** on the computer and switch on "Pocket Desk" |
| "zenity is missing" on Linux | `sudo apt install zenity`, then install again |
| Linux: it doesn't start | `journalctl --user -u pocketdesk -n 30` shows why |
| Windows: it doesn't start | Look in `%LOCALAPPDATA%\PocketDesk\log.txt` |
| Black or frozen picture on Windows | The computer is locked or asks for permission. That has to be answered there |
| Text doesn't arrive in one window on Windows | That program runs as administrator. Start it normally |
| The phone doesn't connect after an update | One of them is much older. Update both |
| "The update did not work" | Install the newest version over the old one by hand, as at the first time |
