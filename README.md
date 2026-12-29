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
5. Choose **All Chats** instead of a folder and the search works as it always did.

## How it works

- **`SearchMessagesInPeers.swift`** (`TelegramCore`). The server searches one chat or all of them, not a user's folder,
  so each chat is asked by itself (`messages.search`), four at a time, and the answers are merged by date.
- **`SearchMessagesInPeersMerge.swift`**. The rules of merging, as pure functions with 8 unit tests. Chats answer page by
  page, so a message older than what some unfinished chat has reached is held back: otherwise newer ones could appear
  above it later. While the list is short and chats have more, the search goes on by itself, asking the chats that hold
  back the most. A short or empty list is therefore a complete one.
- **`ChatListSearchLensController.swift`, `…Component.swift`, `…Messages.swift`** (`ChatListUI`). The conditions and
  their menus, the row, and one running search.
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

Open the **Project** folder, pull the list down, tap Search and type `mockup`. Three more arguments help with testing:

- `--offline-demo-keep-data` keeps the previous launch's data, to check that saved searches survive a restart;
- `--offline-demo-search-page 1` makes every chat answer one message at a time, to see how pages come together;
- `--offline-demo-long-name` gives the silent chat a long name, to see how the line about it is shortened.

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
All Chats with and without a sender, dates suggested by Telegram, answers one message at a time, saving under your own
name, deleting, a restart, an empty result and the dark theme. The 8 merge tests pass; they were run on their own, not as
part of Telegram's full test suite.

Not checked:

- a real account and server: speed in a large folder, a chat that really fails, limits on frequent requests;
- iPad, other screen sizes, large text and VoiceOver.

Limits:

- At most the folder's 50 most recent chats are searched. The same goes for All Chats once a sender or some chats are
  chosen; archived chats are then left out, unless the folder itself includes them.
- In a private chat the sender is told apart on the device, so "From" in a very long private chat can take many requests.
- Saved searches stay on this device.
- A search with a date suggested by Telegram ("November 2026") cannot be saved; one with "Last 30 days" can.

## License

GNU General Public License v2, as Telegram for iOS. See [LICENSE](LICENSE).
