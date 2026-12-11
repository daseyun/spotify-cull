# Spotify Cull

One tap removes the song that's playing:

- Adds it to your "to delete" playlist
- Unlikes it
- Skips to the next song

Works on iPhone and Mac. You need **Spotify Premium**.

Setup takes about 10 minutes. You only do it once.

---

## 1. Make a "to delete" playlist

1. In Spotify, create a playlist. Name it anything, like `to_delete`.
2. Tap **Share → Copy link**.
3. The link looks like `open.spotify.com/playlist/ABC123?si=...`
4. Save the part after `playlist/` and before `?`. That's your **Playlist ID**.

---

## 2. Make a Spotify app

1. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) and log in.
2. Click **Create app**.
3. Fill in:
   - **Name:** anything
   - **Description:** anything
   - **Redirect URI:** `http://127.0.0.1:8888/callback` and then click **Add**
   - Check **Web API**
4. Click **Save**.
5. Copy your **Client ID**.
6. Click **View client secret**. Copy your **Client Secret**.

Keep the secret private.

---

## 3. Get your token

Do this on a Mac.

**Step A.** Paste this link in your browser. Replace `YOUR_CLIENT_ID` first.

```
https://accounts.spotify.com/authorize?client_id=YOUR_CLIENT_ID&response_type=code&redirect_uri=http%3A%2F%2F127.0.0.1%3A8888%2Fcallback&scope=user-read-currently-playing%20user-library-modify%20playlist-modify-private%20playlist-modify-public%20user-modify-playback-state
```

**Step B.** Click **Agree**.

**Step C.** The page won't load. That's normal. Click the address bar. Copy everything after `code=`.

**Step D.** Open **Terminal**. Paste this. Replace the three parts in CAPS. Press Enter.

```
curl -X POST https://accounts.spotify.com/api/token \
  -u "CLIENT_ID:CLIENT_SECRET" \
  -d grant_type=authorization_code \
  -d code=CODE \
  -d redirect_uri=http://127.0.0.1:8888/callback
```

Do this within 10 minutes. The code expires.

**Step E.** Copy the text after `"refresh_token":"`. Stop at the next `"`. That's your **Refresh Token**.

---

## 4. Add the shortcut

1. Download **[Spotify Cull.shortcut](Spotify%20Cull.shortcut)** and open it.
2. Paste in your:
   - Client ID
   - Client Secret
   - Refresh Token
   - Playlist ID
3. Click **Add Shortcut**.

It syncs to your iPhone through iCloud.

---

## 5. Use it

Play a song. Run **Spotify Cull**.

**Tip:** Make it one tap on iPhone.
Settings → Accessibility → Touch → **Back Tap** → Double Tap → **Spotify Cull**.
Now double-tap the back of your phone.

---

## Problems?

| Problem | Fix |
|---|---|
| Error when nothing is playing | Play a song first |
| `invalid_client` | Client ID or Secret is wrong |
| `invalid_grant` | Code expired. Redo step 3 |
| Stops working after ~6 months | Token expired. Redo step 3, then re-add the shortcut |
