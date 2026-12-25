# Install and Rollback

**Download:** `TantaSuite-0.1.8.zip` on the [Releases page of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases). The files on the Releases page of this repository are the older, separate edition and do not fit v0.5.0 or v0.5.7.

## What you need

- XI Forever Offline v0.5.0 or v0.5.7, both the game and the server, on Windows. The setup does not install on another version.
- TantaSuite 0.1.8. This add-on is a tab in its window and does not run without it.
- New squad mates. Classic mates and Trusts stay with XI Forever.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch **GambitsRevamped** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_GambitsRevamped** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

While GambitsRevamped is installed, the setup takes XI Forever's own Gambits out of the launcher's start list. Rollback and Remove put it back.

Next: [First steps](First-steps).

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **All changes:** press **Back to how it was before TantaSuite** in the setup. It asks once.
- **When the setup refuses a way back** (after an update of XI Forever, or when a saved copy is damaged): **More actions**, **Remove** takes TantaSuite out.

To take out only GambitsRevamped, start the setup, switch **GambitsRevamped** to **OFF** and press **Install selected**. Your lists stay.

## If you have the older, separate GambitsRevamped

It has its own window and its own installer, and version 0.1.5d or lower. Use one of the two, not both. If the older one still starts with the server, open **Older add-ons** in the setup and press **Switch it off...**. It shows first what it does. Your lists are copied, and the old ones stay where they are.

## Before you update XI Forever

**Please do not press Update now.** The Update button of the XI Forever launcher gives you v0.5.8, and TantaSuite does not install there. If you are on v0.5.0, stay on v0.5.0. If you are on v0.5.7, stay on v0.5.7. No button of my setup takes back an update of XI Forever or what it does to your database.

**v0.5.7: do not update past it yet. v0.5.8 is not supported.**

More, in the TantaSuite wiki: [Install](https://github.com/SirTanta/tantasuite-releases/wiki/Install) and [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove).
