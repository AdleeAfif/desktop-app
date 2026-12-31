# Desktop apps

Downloads of my small Windows apps. This repository holds only the finished programs, not their code.

| App | What it does | Download |
| --- | --- | --- |
| **Toolbox** | Small everyday tools in a toolbox on your desktop | [Toolbox.exe](https://github.com/AdleeAfif/desktop-app/releases/download/toolbox/Toolbox.exe) |

## Toolbox

<p align="center">
  <img src="images/toolbox.png" width="480" alt="An open red toolbox with six tools around it: QRDriver, Comparer, Compressor, Converter, Concealer, and GitSaw">
</p>

A toolbox that sits on your desktop, behind your other windows. Click it and the tools pop out. Pick one and it rises out of the box, then drops back in when you close it.

| Tool | What it does | Works offline |
| --- | --- | --- |
| **QRDriver** | Turns a link into a QR code, with an optional logo, or shows where a QR code in a picture goes before you open it | Yes |
| **Comparer** | Shows what changed between two texts, text files, PDFs, or pictures | Yes |
| **Compressor** | Makes a photo, PDF, or video smaller, or fits a video to Discord, WhatsApp, Instagram Stories, or email | Yes |
| **Converter** | Changes pictures, PDFs, and videos to other formats, or joins pictures and PDFs into one PDF | Yes |
| **Concealer** | Hides details on a photo or PDF, such as an IC or bank statement, before you share it | Yes |
| **GitSaw** | Downloads a folder, chosen files, or a release from GitHub or GitLab | No |

Everything runs on your own computer. Your files and text are not uploaded, and there is no account.

### Install

1. Download [Toolbox.exe](https://github.com/AdleeAfif/desktop-app/releases/download/toolbox/Toolbox.exe) and put it in a folder where it can stay, such as Documents.
2. Open it. There is no installer.
3. Windows may warn about an unknown publisher, because the app has no paid certificate. Choose **More info**, then **Run anyway**.

It needs 64-bit Windows and Microsoft Edge WebView2, which comes with Windows 11. Without WebView2, tools open in Edge or Chrome windows instead.

### Use

- **Move it:** drag the box.
- **Open files quickly:** drag them onto the box, and only the tools that can use them pop out. Drop the files on the tool you want, or drop them on the box and then click a tool.
- **See more tools:** scroll, or click the arrows, when they don't all fit.
- **Change it:** right-click the box for its size, its colour, starting with Windows, and exit.

### Update

Toolbox looks for a new version when it starts and once a day. When there is one, a yellow arrow appears on the box. Click it and choose **Update**. Toolbox checks that the update is genuine before installing it, then reopens in the same spot.

To look right away, right-click the box and choose **Check for updates**.

Versions before 1.11.0 can't update themselves, so download the app again.

### Remove

Right-click the box, untick **Start with Windows** if it is on, and choose **Exit**. Then delete `Toolbox.exe` and the folder `%LOCALAPPDATA%\Toolbox`.
