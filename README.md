# Search Lens for Telegram iOS

Search that stays where you opened it. Open search from a chat folder and it looks only in that folder's chats. The
conditions (folder, chats, sender, period, type) are a row under the search field, so you always see what is being
searched and can change it in two taps. If a chat does not answer, its name is shown with a **Retry** button instead of
a silently shorter list. A useful combination can be saved and brought back with one tap.

Demo video: [`demo-small.mp4`](demo-small.mp4) (27 s, loops).

https://github.com/user-attachments/assets/7e9747f3-a15e-416e-9e8f-95f6eb83ebe5

| | | |
|---|---|---|
| ![A chat that did not respond is named](screenshots/1-incomplete-results.png) | ![Sender, period and type narrowed down to one file](screenshots/2-conditions-and-save.png) | ![A saved search first in the row](screenshots/3-saved-search.png) |

> **Preview.** The film and the stills were captured in the iOS Simulator with an offline demo account. People, chats
> and messages are fictional. **The search answers, and the chat that stays silent until Retry, are played by the demo
> mode, not by Telegram's servers.** The video cuts pauses. Nothing here has been tested on a real account.

## How you use it

1. Pull down the chat list in a folder and tap **Search**. The first condition is already that folder.
2. Type a word. The line under the conditions says where it was looked for: **Searched 4 of 4 chats**, or
   **Print Shop didn't respond · results are incomplete**, with **Retry**.
3. Tap a condition to change it: some of the folder's chats, one sender, the last 7 days, 30 days or year, or only
   media, links, files, music or voice.
4. **★ Save** keeps the words and all the conditions under a name. Saved searches come first in the row while the search
   field is empty. Tap one to run it; hold it to delete it.
5. Choose **All Chats** instead of a folder and the search works as it always did, Downloads tab included. An artist
   tapped in the music player is looked for in all chats too, whichever folder is on screen.

## How it works

- **`SearchMessagesInPeers.swift`** (`TelegramCore`). The server searches one chat or all of them, not a user's folder,
  so each chat is asked by itself (`messages.search`), four at a time, and the answers are merged by date.
- **`SearchMessagesInPeersMerge.swift`**. The rules of merging, as pure functions. Chats answer page by
  page, so a message older than what some unfinished chat has reached is held back: otherwise newer ones could appear
  above it later. While the list is short and chats have more, the search goes on by itself, asking the chats that hold
  back the most. Once every chat has answered, a short or empty list is therefore a complete one. A chat is waited for
  10 seconds; one that stays silent is named, and the others go on without it. If nobody has answered in that time, as
  without a connection, the search stops waiting for all of them. Secret chats are asked first: they are searched on the
  device and need no connection. The first answers of all the chats are waited for
  30 seconds in all; chats not reached by then are counted as not responding, and **Retry** asks them.
- **`ChatListSearchLensConditions.swift`, `…Controller.swift`, `…Component.swift`, `…Messages.swift`** (`ChatListUI`). The
  conditions and how they change, their menus, the row, and one running search.
- **`SearchLensSettings.swift`** (`TelegramUIPreferences`). Saved searches, in the account's local preferences.
- Small changes in the existing search screen (`ChatListSearchContainerNode`, `ChatListSearchListPaneNode`,
  `ChatListSearchPaneContainerNode`) connect these. Strings are in `Localizable.strings` under `SearchLens.*`.

## Applying the change

The patch is made against Telegram-iOS commit
[`4334a025cfdfcbf10ed5d98d5f07914797e7c19f`](https://github.com/TelegramMessenger/Telegram-iOS/commit/4334a025cfdfcbf10ed5d98d5f07914797e7c19f).
Apply it to that clean commit **by itself**. The patches of our other ideas (Folder Focus, Draft Shelf, Reader Resume)
change the same demo files, so two of them do not apply on top of each other.

```sh
git clone --recursive https://github.com/TelegramMessenger/Telegram-iOS.git
cd Telegram-iOS
git checkout 4334a025cfdfcbf10ed5d98d5f07914797e7c19f
git submodule update --init --recursive
git apply --check /path/to/search-lens-telegram-ios.patch
git apply /path/to/search-lens-telegram-ios.patch
```

Then follow the upstream build instructions for a simulator configuration and valid signing inputs:

```sh
python3 build-system/Make/Make.py build \
  --configurationPath="$CONFIG_JSON" \
  --codesigningInformationPath="$SIGNING_DIR" \
  --buildNumber=1 --configuration=debug_sim_arm64
```

The repository pins Xcode 27.1 and Bazel 9.2.0. The local build used Xcode 27.3, an existing Bazel cache and
machine-specific build settings, which are not in the patch. A build from a fresh clone has not been tried.

## Running the demo

Install the build on a dedicated simulator. Set `UDID` to its identifier from `xcrun simctl list devices`. No Telegram
login is needed. Every launch resets the fictional account, and only it.

```sh
xcrun simctl launch --terminate-running-process "$UDID" ph.telegra.Telegraph --search-lens-demo
```

Open the **Project** folder, pull the list down, tap Search and type `mockup`. Seven more arguments help with testing:

- `--offline-demo-keep-data` keeps the previous launch's data, to check that saved searches survive a restart;
- `--offline-demo-search-page 1` makes every chat answer one message at a time, to see how pages come together;
- `--offline-demo-long-name` gives the silent chat a long name, to see how the line about it is shortened;
- `--offline-demo-silent-chat` lets the silent chat's 10 seconds run out, instead of failing at once;
- `--offline-demo-no-network` leaves every search without an answer until **Retry** is tapped;
- `--offline-demo-download` adds a file that has just been downloaded, so **All Chats** has a Downloads tab;
- `--offline-demo-music` adds two songs by one made-up artist, in the Project folder and outside it.

### Demo-only code

It runs only with `--search-lens-demo`. The feature does not need it, and it can be left out as a whole:

- `submodules/TelegramCore/Sources/OfflineDemo/OfflineDemo.swift`: the offline account;
- `submodules/TelegramCore/Sources/OfflineDemo/OfflineDemoSearch.swift`: the stand-in for the server's search;
- `submodules/TelegramUI/Sources/OfflineDemoSeed.swift`: the fictional people, chats and messages;
- the blocks under `OfflineDemo.isEnabled` in `Account.swift`, `Network.swift`, `SearchMessages.swift`,
  `SearchMessagesInPeers.swift`, `AdPeers.swift`, `SearchPeers.swift`, `AppDelegate.swift` and `ApplicationContext.swift`
  (with `offlineDemoMerged`).

## Verification and limits

Checked in the simulator with the demo account: the whole path of the video, choosing several chats, changing folders,
All Chats, dates suggested by Telegram, answers one message at a time, saving under your own name, deleting, a restart, an
empty result and the dark theme. In the latest version: Saved Messages found in All Chats but not in a folder without
it, an artist tapped in the player, and the search in a folder with Retry. In the three versions before it: one chat that
stays silent while the others go on, no connection and Retry, the path of the video again, a suggested chat while a period
is set, a saved search whose folder was renamed or deleted, and the Downloads tab in All Chats.

The 38 automated tests of this change pass (merging, time limits and silent chats, which chats of a folder are
searched, how conditions change). They were run on their own, not as part of Telegram's full test suite. Archived chats,
communities, secret chats and folders of more than 50 chats are covered by these tests only: the demo account has none.

Not checked:

- a real account and server: speed in a large folder, a chat that really fails, limits on frequent requests;
- iPad, other screen sizes, large text and VoiceOver.

Limits:

- At most 50 of a folder's chats are searched for messages: the pinned ones, then the most recent, archived ones
  included if the folder has them. All of them are found by name. The same goes for All Chats once a sender or some chats
  are chosen; archived chats are then left out.
- The folder's chats are read when the search is opened or the folder is chosen. A chat added to the folder later, from
  another device, is searched the next time.
- While a folder, some chats or a sender are chosen, the tabs Channels, Apps, Posts and Downloads are hidden. Choose All
  Chats to see them.
- A community shown as one chat is searched through its chats that you are in. If this device has not loaded their list
  yet, the community is named as one that did not respond.
- A saved search whose folder was deleted does not run and says why, unless it names its chats: then those are searched.
  If the folder was renamed, or its place was taken by another one, the new name is shown.
- In a private chat the sender is told apart on the device, so "From" in a very long private chat can take many requests.
- If the connection is lost in the middle of a search, it can take up to 50 seconds to stop.
- Saved searches stay on this device.
- A search with a date suggested by Telegram ("November 2026") cannot be saved; one with "Last 30 days" can.
- When the chat list is scrolled so that its search field is hidden, and an artist is tapped in the player from inside a
  chat, the search opens with a close button that does not respond. This is Telegram's own behaviour: it is the same
  with Search Lens switched off, and the files of that header are not changed here.

## License

GNU General Public License v2, as Telegram for iOS. See [LICENSE](LICENSE).
