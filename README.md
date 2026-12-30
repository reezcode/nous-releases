# Nous

Nous is a Dynamic Island for the MacBook notch. It shows music, meetings, timers, tasks, files and data from other tools in and around the notch.

**[Download the latest version](https://github.com/reezcode/nous-releases/releases/latest)**

## Requirements

- macOS 26 (Tahoe) or later
- An Apple Silicon Mac with a notch

## Install

1. Download and open the `.dmg` file.
2. Drag **Nous** to **Applications**.
3. Open Nous from Applications. macOS blocks the first launch because the app is not notarized by Apple.
4. Go to **System Settings > Privacy & Security**, and click **Open Anyway** next to Nous. This is required only once for each version you install.
5. Complete the setup assistant.

Nous runs in the menu bar (capsule icon) and has no Dock icon.

## Use Nous

| Action | Result |
| --- | --- |
| Hold the pointer over the notch | Opens the island |
| Swipe left or right on the open island | Changes the page |
| Right-click the open island | Shows commands for the current item |
| Drag files to the notch | Stores them on the shelf |
| Press <kbd>⌃⌥T</kbd> | Starts a timer |
| Press <kbd>⌃⌥P</kbd> | Starts a Pomodoro |
| Press <kbd>⌃⌥N</kbd> | Adds a task |

To choose what the island shows, use **Activities** in the menu bar. To change all options in one place, choose **Set Up Nous…**.

## Add modules

Modules show data from other apps and sites. To browse and install them, choose **Nous Store…** from the menu bar. The modules are maintained in the [nous-modules](https://github.com/reezcode/nous-modules) repository, which accepts contributions.

## Update

Nous checks for a new version once a day and shows an alert when one is available. To update, download the new version, quit Nous, and replace the app in Applications. Your settings are kept.

To check manually, choose **Check for Updates…** from the menu bar.

## Uninstall

1. Choose **Quit Nous** from the menu bar.
2. Move Nous from Applications to the Trash.
3. To remove your settings and tasks as well, delete `~/Library/Application Support/Nous`.

## Permissions and privacy

macOS asks for permission when an activity first needs it: Calendar, Bluetooth, the Downloads folder, or control of Music and Spotify. You can decline any of them. Only that activity is affected.

Nous has no accounts, analytics or tracking. It contacts GitHub once a day to check for new versions and module updates. You can turn this off with **Check for Updates Daily** in the menu bar. Modules, Notion sync and feeds connect to their services only if you set them up.

## Report a problem

[Open an issue](https://github.com/reezcode/nous-releases/issues) and include:

- The Nous version, shown by **Check for Updates…**
- The macOS version
- The steps that cause the problem

## License

Nous is free to use. All rights reserved.
