# Desktop apps

Downloads of my small Windows apps. This repository holds only the finished programs, not their code.

| App | What it does | Download |
| --- | --- | --- |
| **Toolbox** | Small everyday tools in a toolbox on your desktop | [Toolbox.exe](https://github.com/AdleeAfif/desktop-app/releases/download/toolbox/Toolbox.exe) |

## Toolbox

<p align="center">
  <img src="images/toolbox.png" width="480" alt="An open red toolbox with five tools around it: URL to QR, Text compare, Compress, WhatsApp chat, and GitHub folder">
</p>

A toolbox that sits on your desktop, behind your other windows. Click it and the tools pop out. Pick one and it rises out of the box, then drops back in when you close it.

| Tool | What it does | Works offline |
| --- | --- | --- |
| **URL to QR** | Turns a link into a QR code, with an optional logo | Yes |
| **Text compare** | Shows the lines that changed between two texts | Yes |
| **Compress** | Makes a photo, PDF, or video smaller, or fits a video to Discord, WhatsApp, Instagram Stories, or email | Yes |
| **WhatsApp chat** | Makes a link that opens a chat without saving the number | Yes, but the chat needs internet |
| **GitHub folder** | Downloads one folder of a public repository as a ZIP | No |

Everything runs on your own computer. Your files and text are not uploaded, and there is no account.

### Install

1. Download [Toolbox.exe](https://github.com/AdleeAfif/desktop-app/releases/download/toolbox/Toolbox.exe) and put it in a folder where it can stay, such as Documents.
2. Open it. There is no installer.
3. Windows may warn about an unknown publisher, because the app has no paid certificate. Choose **More info**, then **Run anyway**.

It needs 64-bit Windows and Microsoft Edge WebView2, which comes with Windows 11. Without WebView2, tools open in Edge or Chrome windows instead.

### Use

- **Move it:** drag the box.
- **Compress a file quickly:** drag a photo, PDF, or video onto the box.
- **See more tools:** scroll, or click the arrows, when they don't all fit.
- **Change it:** right-click the box for its size, its colour, starting with Windows, and exit.

### Update

Toolbox looks for a new version when it starts and once a day. When there is one, a yellow arrow appears on the box. Click it and choose **Update**. Toolbox checks that the update is genuine before installing it, then reopens in the same spot.

To look right away, right-click the box and choose **Check for updates**.

Versions before 1.11.0 can't update themselves, so download the app again.

### Remove

Right-click the box, untick **Start with Windows** if it is on, and choose **Exit**. Then delete `Toolbox.exe` and the folder `%LOCALAPPDATA%\Toolbox`.
