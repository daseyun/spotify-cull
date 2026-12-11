# Spotify Cull

One tap on the song that's playing:

- Adds it to a "to delete" playlist
- Unlikes it
- Skips it

Works on iPhone and Mac. Needs **Spotify Premium**.

---

## 1. Make a playlist

1. In Spotify, make a playlist called `to_delete`.
2. Tap **Share → Copy link**.
3. Keep the part after `playlist/` and before `?`.

That's your **Playlist ID**.

---

## 2. Make a Spotify app

1. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard).
2. Click **Create app**.
3. Name and description: anything.
4. Redirect URI: `http://127.0.0.1:8888/callback` → click **Add**.
5. Check **Web API**. Click **Save**.
6. Copy the **Client ID**.
7. Click **View client secret**. Copy the **Client Secret**.

---

## 3. Add the shortcut

1. Open **[Spotify Cull.shortcut](Spotify%20Cull.shortcut)**.
2. Paste your Client ID, Client Secret, and Playlist ID.
3. Tap **Add Shortcut**.

---

## 4. Run it once

1. Run **Spotify Cull**.
2. Tap **Agree** in Spotify.
3. The next page won't load. That's normal.
4. Copy that page's address.
5. Go back and paste it.

Done. You never do this again.

---

## 5. Use it

Play a song. Run **Spotify Cull**.

**One-tap tip (iPhone):**
Settings → Accessibility → Touch → **Back Tap** → Double Tap → **Spotify Cull**

---

## Stopped working?

Every ~6 months, redo step 4:

1. Open the **Files** app.
2. Go to **iCloud Drive → Shortcuts**.
3. Delete `spotify-cull-token.txt`.
4. Run the shortcut.
