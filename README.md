# SHITTYSTORE
Install apps via Google Play while enrolled via unmanaged window (no policies)

Full version is a google doc [**Here**](https://docs.google.com/document/d/1Xot_ANcvltCZWy5FwJd-fLycQn3laxej59L4-F6nWY0/)

Please also note the apps will delete themselves after a restart/and or a policy check occurs. However, there are ways to keep them for a while. (See [**FAQ**](https://github.com/crosbreaker/SHITTYSTORE/edit/main/README.md#faqtroubleshooting))

__patched: TBA__

__Prerequisites:__

- Chromeos device (works on regular enrolled chromeos devices)
- Unpatched version (TBA)
- Play Store access
- Brain

> **NOTICE**
> Since this is a race condition, it all depends on what hardware you have. the shittier the device, the higher rate of success. if you have a fairly recent device, and it installs the play store before you even finish signing in then **it** is a sign that you will not be able to do this.

__FOR THE SKIDS:
Don’t report this through Google’s VRP. We already did. They ignored us for months, gave no response, and left it hanging. Unless you enjoy earning a nice $0, don’t waste your time. Jackwagon, this includes you as well.__

poc has no justice to how hard it is to do, though, i can say confidently that method 1 has abnormally higher chances then method 2.

**FAQ and Troubleshooting** is in [**HERE**]([https://github.com/crosbreaker/SHITTYSTORE/blob/main/FAQ.md](https://github.com/crosbreaker/SHITTYSTORE/edit/main/README.md#faqtroubleshooting)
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


__Congrats, you have full unrestricted access to the Play Store until it is closed or refreshed (from being inactive)!__
# FAQ/Troubleshooting
**“It didn’t work for me!”**
 This isn’t guaranteed to work every time. It’s also harder on newer, faster Chromebooks. Slower devices give you more time before policies kick in. You usually have under 1–2 seconds before policies take place (on a slow Chromebook, faster Chromebooks will enforce this faster.)

**“It says ‘Deleted by admin’ — am I caught?”**
 Nope. That’s just ChromeOS doing a policy check and cleaning things up after a reboot. try to not reboot inorder to prevent this from happening. Your admin doesn’t get notified and didn’t delete anything themselves.

**“How do I stop the apps from being deleted?”**
 You can’t stop it completely. Once you sign out or reboot, ChromeOS will re-check policies and remove blocked apps. Your best bet is to keep at least one of the apps open at all times — that usually delays deletion for a few hours if you dont reboot/log out. The best strategy is to go to school, Powerwash in the morning, and then do this exploit. You will now be able to play Roblox during class!

**“Why does this even work?”**
 Because ChromeOS is weird. The Play Store setup happens before policies finish loading. So when the Play Protect screen shows up, the system still thinks it’s unrestricted, which opens a small window where you can do pretty much anything.

**“My Play Store went back to being restricted again!”**
 Yeah, that’s expected. Once the policies load, it’ll lock down again. Sometimes the UI will still look unrestricted, but app installs will start failing. Apps installed before will stay.

**“Can my admin see the apps I installed?”**
 @wininit tested this on an enrolled device with an actual admin console. As far as he could tell, no, the apps didn’t show up at all. But we haven’t confirmed this across every possible setup yet, so keep that in mind.
# Misc
- The unrestricted Play Store usually won’t last long — it often crashes after a few minutes.
If you stop interacting with it (even for just a minute), most of the time it’ll close and revert to the managed version.

- While you're installing apps, keep clicking around — scroll through pages, tap into app listings, anything to stay active. This helps delay the crash.

- If it does crash before you finish installing what you need, you’ll have to go through the whole process again.
# CREDITS
Xenophobics (0x06cf) | Finding this bug

Crosbreaker/Wininit | Testing, confirmed apps don't show in gac.

Crosbreaker/Lxrd | Testing, confirmed root cause and confirmed method 2 works.

Crosbreaker/Carbon | Existing lmfao and getting me to stop skidding.

Crosbreaker | skidding. fanx!
