![TeleShelf Pro — your Telegram videos on TV, with the blue shelf icon beside an illustrated television](assets/social-preview.jpg)

# TeleShelf Pro

**Playback, feed and sync fixes (0.67.4)**

New videos no longer disappear when your feed refreshes. Channels and groups you join during the refresh are included too. If your TV can’t load your playback position, you can retry or go back without losing your place. Turning off sync now stops a sync already in progress. TeleShelf avoids rewriting large, unchanged backups in Saved Messages.

**Watch Next thumbnail cleanup (0.67.3)**

When you sign out, TeleShelf now keeps removing Watch Next thumbnails from your TV even if one file can’t be deleted.

**Telegram and crash reporting updates (0.67.2)**

Telegram connections now use TDLib 1.8.71 and OpenSSL 3.5.10, a security update. Optional crash reporting includes a fix for a recurring startup crash caused by invalid cached settings. The libraries that display TV shelves and load thumbnails have been updated.

**Distinct menu icons (0.67.1)**

Connection options now has a globe icon, distinct from the Settings sliders.

**Returning to a channel (0.67.0)**

Channel and group rows keep their order while you browse Home. Back returns to the video you opened or the one that took its place. If Hide watched removes the last video in the row, More still opens the channel or group.

**Automatic cache cleanup (0.66.7)**

Automatic cache cleanup now includes thumbnails, other downloaded media and disposable app files, not just videos. Active playback and account data remain protected.

**Combined cache limit (0.66.6)**

The cache limit now covers the combined size of videos and other cached files. Settings shows total usage against the selected limit.

**Saved-account startup (0.66.5)**

Fixed an intermittent “Account unavailable” message when reopening TeleShelf with a saved Telegram account.

**Android 9 app updates (0.66.4)**

Fixed an issue that could prevent TeleShelf from verifying app updates on Android 9. If your TV shows a verification error, download the 0.66.4 APK and install it over your existing app once.

**Playback updates (0.66.3)**

Updated video playback and AC3, E-AC3, and DTS audio decoding. Removed an unused database compatibility library.

**Comment profile photos and update diagnostics (0.66.1):** Comments show the author’s profile photo when one is available. Optional update failure reports include the stage and technical reason.

**Background access and cache mode (0.66.0):** Open with verified saved access while the app checks Telegram in the background. If the connection stays unavailable, choose **Continue with cache** to browse content saved on this TV and play videos that are fully cached. Choose **Retry Telegram** to return to normal browsing.

**Optional app updates (0.65.0):** Check from About or the access screen, download a verified update in the foreground, then confirm installation in Android. Remind later or skip a version. If your TV runs a version older than 0.65.0, use the manual install instructions below to get these controls.

**Your Telegram videos, at home on TV.**

Browse your joined channels and groups as video shelves. Resume where you stopped,
save something for later, and control everything with your TV remote.

[English](README.md) · [Русский](guides/ru.md) · [Português (Brasil)](guides/pt-BR.md) · [Español (Latinoamérica)](guides/es-419.md)

**Maintenance update (0.64.0):** Updated build tooling and strengthened verification of builds and TV screenshots.

**Next-video headlines (0.63.1):** The next-video preview shows the complete post headline instead of cutting off words or emoji at the old title limit. Long headlines wrap and use an ellipsis when needed.

**Joined groups (0.63.0):** Videos and video messages from your joined groups, including forums and archived groups, now appear beside channels. Search your channels and groups together, see member counts and matching menu labels, and keep group names on saved videos. Popular stays limited to channels.

**Favorites** keeps videos for repeat watching. Choose **Add to favorites** in a video’s menu, including during playback, then open Favorites below Watch Later in the side panel. Watching a video or clearing History keeps its favorite; Watch Later remains a separate queue.

**Watched progress:** videos count as watched at 90% of their duration, even if you leave before the final frame. Rewinding below 90% restores resume from that position; autoplay still waits for the video to end.

**Unsupported video formats:** when the TV cannot decode a video's format, the player explains the limitation and offers Back to Home without a useless retry button. Errors that may be temporary still offer Retry.

**Settings:** clearer switches and language/keyboard choices, confirmed quality/autoplay choices, and a cache-size dialog that keeps the slider. Panes remember focus and scrolling; hidden-item removal, cache cleanup and diagnostics show clear errors and retry actions.

**Search keyboard:** a compact keyboard with English plus one selected Russian, Brazilian Portuguese or Latin American Spanish layout. Accents and Ё have dedicated keys, with a separate numbers/symbols page. In Settings → Language → Keyboard languages, choose Automatic, English only, or English plus one of the three languages. Search uses the same choice and keeps focus stable across typing, recent queries and search results.

**Filter channels and groups:** on Channels & groups, open the filter above the grid and type part of a name. Matches update as you type, using the same compact keyboard and language choice as Search. Done closes the editor; clearing the filter restores the full list.

**Loading and focus fixes:** Home keeps Continue Watching available and shows loading placeholders while channel shelves load. If the channel list fails, Retry is available. Dimmed video cards keep their focus outline.

**Reliability and privacy:** Safer account changes and retryable cleanup; channel/search lists continue through hidden or duplicate results. Playback and headset controls, reaction counts and TV launcher updates are more reliable. Video metadata retention is bounded, and backup/diagnostic privacy is hardened.

**Storage:** Rebuildable databases, images and temporary files now use bounded cache storage. Clearing cache keeps your sign-in, history and saved videos; low-storage recovery offers a safe retry. No limit applies only to videos.

**Cache recovery:** After clearing cache, Home automatically reloads channel videos without requiring an app restart.

**News and updates:** Open **Settings → About → TeleShelf on Telegram** and scan the QR with your phone to open [@teleshelf_tv](https://t.me/teleshelf_tv).

**Navigation fixes (0.62.1):** Home keeps visible focus after sign-in. After hiding a Search result, focus returns to a nearby result or the search field. Changing the interface language keeps Settings on Language with the selected option focused. The remote’s Search button opens in-app Search from Channels; Back returns to the channel tile or filter editor. The startup splash is centered. Comment counts refresh correctly, including when no comments remain; if the comments button disappears, focus moves to an available control.

**Post reader (0.62.2):** Post headlines appear in full, without cutting words or emoji or repeating the headline in the body. Posts containing only a headline no longer show a misleading empty-text message.

**Comment focus (0.62.3):** Focused comments keep their complete selection border visible, including the first and last comments and rows reached by scrolling.

**[Download TeleShelf Pro 0.67.4 · build 106](https://github.com/nimec77/teleshelf-pro/releases/latest/download/teleshelf-pro.apk)** · **Downloader code: 6320340**

APK SHA-256:
```text
b56470e0cf821a90e0756d2904d5b8fd70e365598fd277cf4869bd9fded72810
```

**[How to install on your TV](#install-and-sign-in)** · [Check APK availability](https://github.com/nimec77/teleshelf-pro/releases)

The cover is an illustration; the app screenshots below use synthetic data.

[Release availability](https://github.com/nimec77/teleshelf-pro/releases) ·
[Trial, buy or restore](https://t.me/TeleShelfProBot?start=trial) ·
[App support](https://t.me/TeleShelfSupportBot)

Install TeleShelf before starting the trial: the timer starts when you press
**Start free trial** in the Pro bot on your phone.

TeleShelf uses the Telegram API and is an independent, unofficial app. It is
not made or endorsed by Telegram. This repository distributes official APKs;
it does not contain the app's source code.

## Optional app updates

**Android 9 verification error.** Enter code **6320340** in Downloader, or use the official APK linked above. Install version **0.66.4 or later** over the existing app and choose **Update**. Your sign-in, history and settings carry over. You can check the installed version in **Settings → About**.

From version 0.65.0, TeleShelf can offer an optional update while Home is idle or the access screen is settled. You can also choose **Check for updates** in Settings → About, in About before sign-in, or on the locked access screen. **Remind me later** pauses reminders for 72 hours; **Skip this version** hides that build and older offers. Manual checks remain available.

Allow TeleShelf as an installation source when requested, return to the app, then press Update again. Downloads stay in the foreground and use private temporary storage. After verification, a fresh Install press opens Android's confirmation. Update over the existing app to retain your login, library and settings. You can cancel or use the official manual installation steps below; Downloader code **6320340** still points to the public latest, which can differ from an older offer.

Update checks and APK downloads contact GitHub and its delivery network. Those services receive ordinary network information such as your IP address. TeleShelf sends no Telegram account ID, channel list, content, diagnostics ID or update analytics with these requests. This functional traffic is separate from the optional diagnostics-sharing choice. See the [privacy policy](PRIVACY.md).

## A TV view of your channels

- **Home:** popular videos, latest posts and shelves for the channels you follow.
- **Keep your place:** playback resume, History and progress sync through your own Saved Messages.
- **Make a list:** Watch Later for your queue, Favorites for repeat watching, and a reversible Hide watched setting for Home and channel pages.
- **Find a video:** search your subscriptions or use Telegram's free public search quota.
- **Watch comfortably:** quality and speed controls, embedded audio tracks and subtitles when the file provides them.

The following are actual app UI captures rendered with synthetic test data.
Thumbnails and video pictures are absent in these previews. Select an image
to view it at full size.

| Home | Player |
| --- | --- |
| [![Home showing video shelves and a Resume action with synthetic titles](assets/screenshots/home.png)](assets/screenshots/home.png) | [![Player controls showing progress, play, seek and playback speed](assets/screenshots/player.png)](assets/screenshots/player.png) |
| **Search** | **Start trial** |
| [![Search with All Telegram, Subscriptions and Channels tabs and synthetic results](assets/screenshots/search.png)](assets/screenshots/search.png) | [![Trial screen with the Pro bot QR, trial instructions and Check access button](assets/screenshots/trial.png)](assets/screenshots/trial.png) |

## What you need

An Android TV or Google TV device running **Android 8.0 or later**, with a
32-bit or 64-bit ARM processor, a remote, an internet connection and Telegram
on your phone. Android-based Fire TV devices may run the sideload APK;
device compatibility still needs launch verification. Vega OS, Apple TV
and x86 devices are unsupported by this APK.

The interface is available in English, Russian, Brazilian Portuguese and
Latin American Spanish. TeleShelf plays videos from your own Telegram
account; it does not supply subscriptions or a content catalog.

## Install and sign in

Download the official APK above or use Downloader on the TV.
Install the app before starting the trial.

### Download directly on the TV

1. Install **Downloader by AFTVnews** from your TV's supported app store.
   See the [official Downloader page](https://www.aftvnews.com/downloader/) to
   identify the app. Open Downloader on the TV.
2. Enter **6320340** in Downloader and load it.
3. Downloader downloads **teleshelf-pro.apk**. Alternatively, open the
   [Releases page](https://github.com/nimec77/teleshelf-pro/releases) and choose
   that file under **Assets**. Source-code ZIP/tar.gz files are not installers.
4. When Android asks, allow **Downloader** to install apps. The setting may be
   called **Install unknown apps** or **Unknown sources**; names and locations
   vary by TV. Return to Downloader and open the downloaded APK again if needed.
5. Choose **Install**, then **Open**. For an update, install over the existing
   TeleShelf app to keep your Telegram login, history and settings. Keep its data.

Code **6320340** targets the stable GitHub APK URL. If the shortener is unavailable,
enter the full address in Downloader:

```text
https://github.com/nimec77/teleshelf-pro/releases/latest/download/teleshelf-pro.apk
```

The app and installation process have been successfully tested on a physical
Android TV.

### Transfer from an Android phone

Use this alternative only if [LocalSend](https://localsend.org/download) is
available and usable on your TV (a mouse may be needed):

1. On the phone, open the official Releases page and download the `.apk`
   from **Assets**, or save the [official Telegram APK document](https://t.me/teleshelf_pro/42).
2. Open LocalSend on the Android phone and TV, connected to the same local
   Wi-Fi/network. On the phone, select the APK and send it to the TV; accept
   the transfer on the TV.
3. Open the received APK using LocalSend or the TV's file manager. If prompted,
   allow that app to install APKs, then choose **Install** and **Open**.

LocalSend availability, remote control and opening APKs depend on the TV.
Phone-to-TV transfer using only the remote remains unverified; LocalSend may
need a mouse.
iPhone users should use the direct TV method above.

### Sign in, then start the trial

1. Open TeleShelf on the TV. Use Telegram's device-link QR scanner on your
   phone to scan the TV's login code and confirm the connection. Enter your
   Telegram two-step verification password on the TV if requested.
   Press Back to close the keyboard, then use **Show password** / **Hide password**
   to check your entry. Return to the field to continue typing.
2. On the phone, open [@TeleShelfProBot](https://t.me/TeleShelfProBot?start=trial)
   with **the same Telegram account**. Press **Start free trial** when you
   are ready to begin the account's 14 days. Installing or opening the bot
   starts nothing.
3. Return to TeleShelf. Choose **Check access** if the access screen remains.
   Existing trial/purchase: send `/restore` to the Pro bot; it preserves the
   original trial deadline.

### Updating and common problems

- **Update:** download the new official APK and install it over TeleShelf.
  TeleShelf can check for updates; installation requires your confirmation. Uninstalling removes local app data.
- **Downloaded a ZIP?** Return to **Releases → Assets** and select the APK.
- **Installation is blocked?** Allow the app opening the APK to install apps
  in your TV settings. Check your model supports Android APK installation.
- **App not installed / incompatible?** Check Android 8.0+, an ARM processor
  and the official signing certificate below. Contact support with the TV
  model, Android version and exact error.
- **Access does not appear?** Use the same Telegram account on phone and TV,
  send `/restore` to the Pro bot and choose **Check access** on the TV.

App/install help: [@TeleShelfSupportBot](https://t.me/TeleShelfSupportBot).

## Fourteen days, then a one-time purchase

Every account gets **one 14-day trial**, including previous TeleShelf users.
It starts only when you press **Start free trial** in
[@TeleShelfProBot](https://t.me/TeleShelfProBot?start=trial) on your phone.
Installing the APK or opening the bot starts nothing. Another TV, a reinstall
or `/restore` keeps the original deadline.

After the trial ends, browsing and playback require a **one-time Telegram
Stars purchase**. There is no subscription or continuing free mode. The bot
shows the standard price, **500 Stars worldwide**, before you confirm checkout.
You can buy before starting a trial. A purchase belongs to your Telegram
account and unlocks the app until a signed revocation, such as after a refund.
Read `/terms` in the Pro bot before buying; use `/paysupport` there for payment help.

For a new TV or a missing access message, send `/restore` to the Pro bot on
your phone and choose **Check access** on the TV if needed. Restore does not
restart the trial. Support, the user agreement and sign-out remain available
while content access is locked. The TV never sends bot messages or spends Stars.

## Updates and authenticity

Official release files are available in
[GitHub Releases](https://github.com/nimec77/teleshelf-pro/releases) and as APK
documents in [@teleshelf_pro](https://t.me/teleshelf_pro). News is in
[@teleshelf_tv](https://t.me/teleshelf_tv). Each release identifies its
version and the APK's SHA-256. Both mirrors must contain identical bytes.

Compare the downloaded file's SHA-256 with that release's published hash.
The APK hash changes for every build; the signing certificate identifies
official updates. Its SHA-256 is:

```text
4e5bc630c2a119d9ce22abe9f77a1191be749eac50af3ec4a306214a53fe768c
```

On a computer with Android SDK Build Tools, inspect the certificate with
`apksigner verify --print-certs teleshelf-pro.apk`. Check the
`Signer #1 certificate SHA-256 digest` against the fingerprint above. Use
`shasum -a 256 teleshelf-pro.apk` on macOS, `sha256sum teleshelf-pro.apk` on
Linux or `Get-FileHash .\teleshelf-pro.apk -Algorithm SHA256` in PowerShell
to inspect the file hash. A copy signed with a different certificate is
not an official update and can expose your Telegram session.

## Privacy and help

Videos are fetched directly by your own Telegram session. TeleShelf operates
no server-side media cache or content catalog. The Pro bot retains your
Telegram account id, the original trial dates and purchase records for access
and restore. Optional crash and usage reports are off until you consent.
[Current privacy policy](https://github.com/nimec77/teleshelf-pro/blob/main/PRIVACY.md)
(English). The in-app user agreement is available from Support and About.

- App problems and feedback: [@TeleShelfSupportBot](https://t.me/TeleShelfSupportBot).
- Trial, purchase, restore and `/paysupport`: [@TeleShelfProBot](https://t.me/TeleShelfProBot).
- Official files: [@teleshelf_pro](https://t.me/teleshelf_pro).
- News: [@teleshelf_tv](https://t.me/teleshelf_tv).
