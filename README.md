# Your Plate — standalone app

A self-contained app (no build step, no backend) that tracks calories/macros
against daily goals, using OpenAI's vision model to read meal photos.

## 1. Host it (needs to be on https:// to install to your home screen)

Easiest free options — pick one:

**Netlify Drop (30 seconds, no account needed)**
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page
3. You'll get a URL like `random-name-123.netlify.app` — open that on your phone

**GitHub Pages**
1. Create a new repo, upload these files
2. Repo Settings → Pages → deploy from `main` branch, root
3. Your app will be at `https://<username>.github.io/<repo>/`

## 2. Add it to your home screen

- **iPhone (Safari):** open the URL → Share icon → "Add to Home Screen"
- **Android (Chrome):** open the URL → ⋮ menu → "Add to Home screen" / "Install app"

It'll open full-screen, no browser bar, with its own icon — feels like a native app.

## 3. Add your OpenAI API key

Open the app → tap the ⚙ icon → paste your key from platform.openai.com
(Settings → API keys, needs billing enabled). It's stored only in the
browser on your phone (localStorage) — never sent anywhere except directly
to OpenAI when you snap a photo.

## Important: CORS

OpenAI's API doesn't always allow being called directly from a browser tab
(a security restriction called CORS). If, after adding your key, the photo
analysis fails with a network/CORS-looking error, the fix is a tiny relay
server between your app and OpenAI. The smallest version of that is a
Cloudflare Worker (free tier):

```js
export default {
  async fetch(req) {
    const body = await req.text();
    const resp = await fetch("https://api.openai.com/v1/chat/completions", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": req.headers.get("Authorization"),
      },
      body,
    });
    return new Response(resp.body, {
      status: resp.status,
      headers: { "Access-Control-Allow-Origin": "*", "Content-Type": "application/json" },
    });
  },
};
```

Deploy that at workers.cloudflare.com (free), then change the fetch URL in
`index.html` from `https://api.openai.com/v1/chat/completions` to your
worker's URL. Ask me and I'll walk through it if you hit this.

## Daily reset

Meals are tagged with the date they were logged. On midnight rollover (or
next time you open the app after midnight), the log clears automatically —
your calorie/protein/carb/fat targets stay saved.
