# Christmas Together — Leo Club Of Athugalpura
GitHub -> Netlify. Static frontend + Netlify Function + Netlify Blobs. No
Cloudflare, D1, database account, API key, build framework, or local terminal needed.

## Deploy via browser
1. Create a private GitHub repository, e.g. leo-christmas.
2. Extract this ZIP and upload ALL contents at the repository root (not the ZIP
   and not a wrapper folder). Check package.json and netlify.toml are visible
   alongside public/, lib/ and netlify/.
3. Netlify dashboard > Add new project > Import a Git repository > GitHub.
4. Select your repository and main branch. Build settings are in netlify.toml:
   base directory = root, build command = npm run build, publish = public,
   functions = netlify/functions.
5. Deploy. Netlify installs the one dependency and provisions the Blobs store
   automatically when the function is used. No environment variables needed.
6. Open the actual netlify.app URL. At /api/wishes check the JSON. Before the
   deadline, it must not include names, messages or photos. Test in a second
   browser to verify that the wish counter is shared.

Netlify Blobs store: leo-christmas-wishes. Each idempotent submission is one
private JSON object with name, wish, compressed 128px JPEG avatar and timestamp.
The server reveals the wishes at 2026-12-25 00:00 Sri Lanka time. The 20-wish
goal is visual only. There is no fixed submission limit; hosting/storage
quotas apply. After reveal, messages are loaded in pages and only downloaded
again when the count changes.

The public URL is accessible without member authentication and messages are
revealed to anyone visiting after the deadline. Send the URL only to members
and obtain consent. Site admins may view stored blobs before midnight. No
moderation or invitation verification is implemented. Free usage limits
apply. A 15-second shared-tree poll is used. Submit a test wish before sharing
and delete only the known test blob in Netlify's Blobs management if desired.

Music loads from the public-domain online source used in the previous version;
the visitor must tap the speaker, and the remote source must be available.
Track: John Baptiste Calkin, I Heard the Bells on Christmas Day (Pracchia-78,
public-domain instrumental, Wikimedia Commons).
