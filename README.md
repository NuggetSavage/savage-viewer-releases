# Savage Viewer

A third-party viewer for Second Life, for Windows.

> Savage Viewer is **not made or supported by Linden Lab**, the makers of Second Life.

## Download

1. Open [the newest release](../../releases/latest).
2. Download `savage-viewer-<version>.exe`.
3. Put it in its own folder and rename it to **`savage-viewer.exe`**. Only a file with that exact name can update itself.
4. Run it.

When a new version is out, the login screen shows **Update to v…** at the bottom right. It downloads the new version, checks it, keeps your old one and restarts.

Each release also has a `.sha256` file: the Update button uses it to check the download.

## Report a problem

[Open an issue](../../issues/new/choose) on this page. After a crash, the viewer's crash window offers to send a report; nothing is sent unless you click.

## Not made by Linden Lab

Savage Viewer is a third-party viewer. It is **not provided or supported by Linden Lab**. Don't contact Linden Lab support about it.

You must follow Linden Lab's [Terms of Service](https://secondlife.com/app/tos/) and [Third Party Viewer Policy](https://secondlife.com/corporate/third-party-viewers) when you use it.

## Support

Savage Viewer is a personal project, shared with a few friends. It comes with **no support** and no guarantee. Use it at your own risk.

## Privacy

Savage Viewer collects nothing for us, and we receive no data from you.

It connects to these services:
- **Second Life (Linden Lab):** your login and everything in-world, the same as any viewer: the grid, map, destination guide, voice, and the viewer statistics Linden Lab asks every viewer to send. Linden Lab's [privacy policy](https://lindenlab.com/privacy) applies.
- **Websites shown in-world** (parcel and shared media) load from their own sites, as in any viewer.
- **GitHub:** the Update button and the login screen's News read this page's releases and news file. GitHub sees your IP address.
- **Optional downloads, only when you agree:** the media plugin pack and the FFmpeg pack for Director videos come from another open-source viewer project's GitHub releases; DLSS comes from NVIDIA's GitHub.
- **GIF search** (Giphy or Klipy) is hidden until you enter your own key. Then it sends your search to that service.
- **Link previews** in IMs and group chats: links to well-known sites load a preview by themselves; other links wait for your click (nearby chat: off by default). The linked site sees your IP address. You can set this to Never in Preferences › Chat.
- **Crash reports** are sent only if you click to send one. They are posted as an issue on this GitHub page, under your own GitHub account.

## Source code

Savage Viewer is free software under the GPL-3.0 licence. The source code is available on request. The authors of the code it builds on are credited in the viewer (Help › About).
