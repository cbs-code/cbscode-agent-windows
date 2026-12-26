<div align="center">

# CBSCode for Windows

**Run your AI coding lanes on your own Windows PC.**

[Website](https://cbscode.com) · [Documentation](https://cbscode.com/docs/) · [Release notes](https://cbscode.com/changelog/) · [Security & data](https://cbscode.com/security/) · [Report a problem](https://github.com/cbs-code/cbscode-agent-windows/issues/new/choose)

</div>

CBSCode gives you AI coding agents, called **lanes**, that work on your real repositories. You tell them what you need, follow their work, and approve the risky steps in one web panel. On Windows, CBSCode is an app beside the clock. It sets up a small Linux machine of its own, and your lanes work inside it. You don't need to know Linux.

This page is for downloads, help, and reports. It doesn't hold the app's source code: CBSCode is proprietary software ([license](#license)).

**On another system?** [CBSCode for Mac](https://github.com/cbs-code/cbscode-agent-macos) · [The CBSCode agent for Linux](https://github.com/cbs-code/cbscode-agent)

## What you need

- A 64-bit PC with Windows 11, or Windows 10 version 22H2, and virtualization turned on in the firmware
- 8 GB of memory (16 GB is better) and 20 GB of free disk space
- A CBSCode organization. If you don't have one, start at [cbscode.com](https://cbscode.com)

We've tested the app on Windows Server 2025. We haven't run it on Windows 11 or Windows 10 ourselves, so if something doesn't work there, please [tell us](https://github.com/cbs-code/cbscode-agent-windows/issues/new/choose).

## Install

1. In the panel, open **Settings › Machines** and go to **Add your own computer or server**. Choose **Windows**.
2. Press the Windows key, type **PowerShell**, and press Enter. Paste this line there and press Enter again. You don't need to run PowerShell as an administrator.

   ```powershell
   irm https://get.cbscode.com/install.ps1 | iex
   ```

   The script checks the download against the release's signature before it installs anything.
3. The CBSCode window opens. If it says that Windows Subsystem for Linux (WSL) is off, press **Turn on WSL…**. Windows asks for permission once and then has to restart. After you sign in again, CBSCode opens by itself and continues.
4. CBSCode sets up its Linux machine. This takes 5 to 15 minutes the first time.
5. When the window says *Not connected yet*, press **Connect to CBSCode…** and paste the key from the panel's page. The key works once, for 15 minutes.

## What lanes can reach on your PC

- **Your files:** only the folders you share, and only for the lanes you choose. To share one, choose **Share a folder…** in the app's menu. Lanes work on the files themselves, not on a copy, so share a folder that's in Git or that you have a backup of.
- **Your PC itself:** nothing else. Lanes can't connect to it or to programs that listen only on it. They use Linux programs, so they can't run Visual Studio.
- **Other computers in your network:** only after you approve each one.
- **The internet:** yes.

## What leaves your PC

Lane chat leaves your PC in full, including code that appears in it, so that the panel can show it. So do the status and a short summary of larger jobs, and the machine's status. Before anything leaves, the agent masks the values in your vault and known token formats.

Your keys and passwords stay in a vault inside the app's Linux machine, and we can't open it. We hold no copy of your repositories unless you keep them in CBSCode Git or on a CBSCode cloud machine. CBSCode is not end-to-end encrypted. The full picture, with the limits of each protection, is on [Security & data](https://cbscode.com/security/).

## Updates and release notes

The agent inside the Linux machine updates itself, and it installs only releases signed with our keys. The app itself changes rarely. To update it, run the PowerShell line again. Your Linux machine and its settings stay. What's new is in the [release notes](https://cbscode.com/changelog/).

## Remove it

Open the app's menu and choose **Remove CBSCode from this computer…**, or uninstall it in **Settings › Apps**. The app disconnects your PC from CBSCode and deletes its Linux machine with everything in it, so push any work you want to keep first. Your own files stay as they are, and so does WSL.

## Get help and report a problem

- **The app says it couldn't start its machine:** check your internet connection. The app tries again by itself.
- **Turning on WSL doesn't help:** virtualization is probably turned off in the PC's firmware (BIOS or UEFI). It's called *Intel VT-x*, *AMD-V*, or *SVM* there.
- **You don't see the app:** look beside the clock, behind the **^**, and click the icon.
- **Something else is wrong:** [open an issue](https://github.com/cbs-code/cbscode-agent-windows/issues/new/choose).
- **Your account, your organization, or a payment:** write to **support@cbscode.com**.

Issues are public. Never post keys, tokens, passwords, one-time keys, or private host names.

## Report a security issue

Write to **security@cbscode.com**, never in a public issue. [SECURITY.md](SECURITY.md) says what to send.

## License

© 2027 CBSAlgo Inc. All rights reserved. Use is subject to CBSCode's [Terms of Service](https://cbscode.com/terms/). The app includes third-party software under its own licenses: see [NOTICE](NOTICE).
