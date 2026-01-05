# SHITTYSTORE
Install apps via Google Play while enrolled via unmanaged window (no policies)

patched: TBA

Prerequisites:

- Chromebook (should work on all devices)
- Unpatched version (TBA)
- Play Store access
- Brain

> **NOTICE**
> Since this is a race condition, it all depends on what hardware you have. the shittier the device, the higher rate of success. if you have a fairly recent device, and it installs the play store before you even finish signing in then **it** is a sign that you will not be able to do this.

poc has no justice to how hard it is to do, though, i can say confidently that method 1 has abnormally higher chances then method 2.

**FAQ and Troubleshooting** is in [**HERE**](https://github.com/crosbreaker/SHITTYSTORE/blob/main/FAQ.md)

# Method ([Link](https://drive.google.com/file/d/18qyVSOxYtHxTqfp6nmkYpOMIcYNh7R1H/))
1. Powerwash, set up as usual. Upon logging in, turn off your Wi-Fi.
1a. Sign out and delete your account. Continue by re-adding your account and log in, before turning off wifi.
2. Wait for the Play Store installation error to appear.
3. Open settings, go to the accounts tab.
4. Turn Wi-Fi back on, retry installation in the error window. Then click "add Google account" (if this doesnt show move to **method 2** and create a new account as quickly as you can. Make sure you have created the account before installation has completed; otherwise, that external account might not show (meaning you might have to restart the process. Check out step 5).
5. Wait for the Play Store to finish installing. Wait for the "Play Protect is on" notification. If it doesn't pop up directly, use the taskbar to check for notifications. Click "Play Protect is on," return to the main Play Store menu, and then go to the account selector. Click the drop-down multiple times to see if the external account shows.

# Method 2 ([Link2](https://drive.google.com/file/d/1GlcBDKnelOgDIiKGjv5DATM-YWYe0xO4/))
1. Continue after step 2 in method 1.
2. Turn wifi back on, and retry installation.
3. Wait for the Play Store to finish installing. Wait for the "Play Protect is on" notification. If it doesn't pop up directly, open the notification center. Click the "Play Protect is on" notification, then return to the main Play Store menu, it will show a unmanaged play store under your account.


Congrats, you have full unrestricted access to the Play Store until it is closed or refreshed (from being inactive).

# CREDITS

Xenophobics (0x06cf) | Finding this bug

Crosbreaker/Wininit | Testing, confirmed apps don't show in gac.

Crosbreaker/Lxrd | Testing, confirmed root cause and confirmed method 2 works.

Crosbreaker/Carbon | Existing lmfao and getting me to stop skidding.

Crosbreaker | skidding. fanx!
