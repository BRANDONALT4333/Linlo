# Linlo
Linlo is a free, public domain, flexible Bash-based filesystem search utility that makes finding files and directories from your terminal simple and easy. Search your system by name, filter results by files or directories, and choose between partial and exact-name matching. Includes command-line search, OS and distribution detection, system information, version reporting, and built-in help. Supports Linux, FreeBSD, and macOS. Requires `findutils`.

You can view the previous archives here: https://sites.google.com/view/linlofilefinder/downloads

**Free with EWSW 2.0 — Love over profit. Freedom without obligation.**

How to build locally:

Linlo is distributed as a standalone executable file named linlo. This guide explains how to manually install, update, and uninstall Linlo on Linux, FreeBSD, and macOS.

FreeBSD users: Please ensure you have installed the dependencies listed on the Dependencies page below before running Linlo. Users of FreeBSD **must ensure findutils is installed**. If not, use the command provided on the bottom of the page.

macOS users: Please ensure you use the beta version of Linlo. **It is not listed on the GitHub.** Download on my site: https://sites.google.com/view/linlofilefinder/downloads

# Linux, Mac & FreeBSD Installation Guide

# 1. Download Linlo
Download the latest linlo executable from the Linlo website or from the GitHub. macOS users must use the beta build from my website.

The file will normally be saved to your ~/Downloads directory.

# 2. Install the dependencies
Before running Linlo, install the dependencies listed on the Dependencies page for your operating system. A ton of OS's are listed below, and since its Linux, 9 times out of 10 it should be able to install on any distro. If your specific OS isnt listed, you may contact me via Discord at eclipsegmdwastaken, TikTok at @eclipsegmdwastaken, Smolish at @eclipse, and email via brandonlavine59@gmail.com. I can give you specific OS package manager that should work since all Linlo needs is Bash and findutils.

FreeBSD users must install findutils before proceeding.

# 3. Open a terminal
Open your terminal application.

# 4. Create your local binary directory
Run:

mkdir -p ~/.local/bin

This creates a directory for executable programs installed specifically for your user account.

# 5. Move Linlo out of Downloads
Run:

mv ~/Downloads/linlo ~/.local/bin/linlo

Linlo is now stored at:

~/.local/bin/linlo

You no longer need to keep the executable in your Downloads directory.

# 6. Make Linlo executable
Run:

chmod +x ~/.local/bin/linlo

This gives the file executable permissions.

# 7. Add ~/.local/bin to your PATH
Your PATH allows you to launch Linlo from any directory without specifying its full location.

Check your current PATH:

echo "$PATH"

If ~/.local/bin is already included, you can skip this step.

Otherwise, add the following line to your shell's appropriate startup file:

export PATH="$HOME/.local/bin:$PATH"

For Bash users, you can add it to ~/.bashrc.

For FreeBSD users, the appropriate file depends on your shell. If you use the default sh shell, you can generally add it to ~/.profile.

After saving the file, open a new terminal or reload the appropriate startup file.

# 8. Run Linlo
You can now launch Linlo from any directory by typing:

linlo

You do not need to use ./linlo or navigate to your Downloads directory.

# 9. Verify the installation
Run:

command -v linlo

The output should point to the Linlo executable inside your .local/bin directory.

For example:

/home/YOUR_USERNAME/.local/bin/linlo

The exact path may vary depending on your operating system and home directory.

If the command returns the correct path and Linlo launches successfully, your installation is complete!

Updating Linlo
If you already have Linlo installed, you can update it by downloading the latest executable and replacing your existing copy.

# 1. Download the latest version
Download the latest linlo executable from the Linlo website.

If a file named linlo already exists in your Downloads directory, your browser may rename the new download to linlo (1) or a similar name.

# 2. Open a terminal
Open your terminal application.

# 3. Replace your existing Linlo executable
If the downloaded file is named linlo, run:

mv ~/Downloads/linlo ~/.local/bin/linlo

If the downloaded file is named linlo (1), run:

mv ~/Downloads/"linlo (1)" ~/.local/bin/linlo

Important: These commands replace the existing Linlo executable. Make sure you select the correct downloaded file before running them.

If your downloaded file has a different name, replace the filename in the command accordingly.

# 4. Make sure Linlo is executable
Run:

chmod +x ~/.local/bin/linlo

# 5. Verify the update
Run:

linlo

Linlo should now launch the newly installed version.

Note: Each subsequent download may have a different filename, such as linlo (2) or linlo (3). Use the actual filename of your downloaded file when replacing the existing executable.

Uninstalling Linlo
To remove Linlo from your system, run:

rm ~/.local/bin/linlo

This removes the manually installed Linlo executable without affecting other files on your system.

If you added ~/.local/bin to your PATH specifically for Linlo and no longer need that entry, you may also remove the corresponding line from your shell's startup file.

That's it! Linlo can now be manually installed, updated, and uninstalled on supported Linux distributions and FreeBSD systems.

# DEPENDENCIES

The Dependencies of Linlo
Linlo has dependencies it needs to properly run, that dependency being Find. To install find, follow these steps:

# Install Find

# 1. Download Find
To install find, install with

Debian based: sudo apt update && sudo apt install findutils

Fedora/RHEL based: sudo dnf install findutils

Arch/Manjaro/Endeavour/SteamOS based: sudo pacman -S findutils

Alpine based: apk add findutils

Tiny Core based: tce-load -wi findutils.tcz

Gentoo based: sudo emerge --ask sys-apps/findutils

Void based: sudo xbps-install -S findutils

openSUSE/SLES based: sudo zypper install findutils

Non-Linux (VERY EXPERIMENTAL!!!)
FreeBSD based (VERY EXPERIMENTAL!!!): pkg install findutils

macOS (EXTREMELY VERY EXPERIMENTAL!!!): brew install findutils (The Brew guide above automatically installs findutils. Only do it like this if your doing it manually.)
