# Nous

Nous is a Dynamic Island for the MacBook notch. It shows music, meetings, timers, tasks, files and data from other tools in and around the notch.

![The setup assistant, with the music player open in the notch and a switch for each activity: Music, Calendar, Tasks, Pomodoro, Timer, Shelf, Downloads, Battery, Devices, and Camera & Mic](images/nous.png)

**[Download the latest version](https://github.com/reezcode/nous-releases/releases/latest)**

## Requirements

- macOS 26 (Tahoe) or later
- An Apple Silicon Mac with a notch

## Install

1. Download and open the `.dmg` file.
2. Drag **Nous** to **Applications**.
3. Open Nous from Applications. macOS blocks the first launch. To allow it, follow the steps in [If macOS blocks Nous](#if-macos-blocks-nous).
4. Complete the setup assistant.

Nous runs in the menu bar (capsule icon) and has no Dock icon.

### If macOS blocks Nous

The first time you open Nous, macOS shows a warning that it could not verify the app. This happens because Nous is not notarized, which means that Apple has not checked it. Continue only if you downloaded Nous from this page.

1. In the warning, click **Done**. Do not click **Move to Trash**.
2. Open **System Settings**, and click **Privacy & Security** in the sidebar.
3. Scroll down to **Security**. Next to the message about Nous, click **Open Anyway**.
4. Enter your password or use Touch ID.
5. If the warning appears again, click **Open Anyway** or **Open**.

You do this once for each version that you install.

| Problem | Solution |
| --- | --- |
| **Open Anyway** is not shown | The button is available for about an hour after macOS blocks the app. Open Nous again, click **Done**, and go back to **Privacy & Security** |
| You clicked **Move to Trash** | Drag Nous from the `.dmg` file to **Applications** again |
| The Mac belongs to a company or school | The administrator might not allow apps that are not notarized |

Apple describes the same steps in [Safely open apps on your Mac](https://support.apple.com/en-us/102445).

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

Nous checks for a new version once a day and shows an alert when one is available. To update:

1. Download the new version.
2. Choose **Quit Nous** from the menu bar.
3. Replace the app in Applications, and open it.
4. [Allow the new version](#if-macos-blocks-nous) in System Settings.

Your settings and tasks are kept. macOS treats each version as a new app, so it can ask again for permissions that you already gave, such as Calendar, and for access to the keys that Nous saved in your keychain.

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
