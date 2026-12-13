# BrightBoard Tutor: put it online

This folder is the full BrightBoard Tutor website. It runs on its own. Nobody needs a Claude account to use it.

**What's inside**

| File | What it does |
|---|---|
| `index.html` | The whole app: tutor room, whiteboard, lessons, games, parent controls and the rest |
| `netlify/functions/ai.mjs` | A small server piece that keeps your AI key secret and adds kid-safety rules |
| `privacy.html`, `terms.html` | **Drafts** you must finish before going public |
| `netlify.toml`, `robots.txt` | Settings for Netlify and Google |

**How it works for families**

- Accounts, kids, stars and sessions are saved **in each family's own browser**, on that device. Nothing about families is stored on a server.
- A family using two devices has two separate copies of its account.
- Clearing the browser data deletes everything.

---

## Do this with a grown-up

Getting an AI key needs a payment card and agreeing to terms, so a parent or guardian should do steps 1 and 2.

### 1. Get an AI key and set a spending limit

1. Go to **console.anthropic.com** and create an account.
2. Add billing.
3. Go to **API Keys** and create a key. Copy it somewhere safe and **never** put it in `index.html` or share it.
4. Under **Limits**, set a **monthly spend limit** you're comfortable with. This matters most: every question kids ask costs a little money. The limit stops surprises if lots of people use the site, or if someone abuses it.

### 2. Put the site on Netlify (free plan)

The "drag and drop" upload on Netlify **does not** run the server piece, so use one of these two ways.

**Option A: GitHub (easiest to update later)**

1. Make a free GitHub account and create a new repository.
2. Upload everything in this folder.
3. In Netlify, choose **Add new site**, then **Import an existing project**, then pick your repository.
4. Leave the build settings as they are and click **Deploy**.

**Option B: Command line**

```
npm install -g netlify-cli
netlify login
netlify deploy --prod
```

Run these inside this folder.

### 3. Add your key to Netlify

In Netlify, go to **Site configuration**, then **Environment variables**, and add:

| Name | Value |
|---|---|
| `ANTHROPIC_API_KEY` | your key from step 1 |
| `ALLOWED_ORIGIN` | your site address exactly, e.g. `https://brightboardtutor.netlify.app` (no slash at the end) |

Then go to **Deploys**, choose **Trigger deploy**, then **Deploy site**.

Optional settings:

- `AI_MODEL` changes the tutor's model. The default is `claude-sonnet-5-5`.
- `AI_MODEL_QUICK` changes the model used for quick tasks. The default is `claude-haiku-5-5`.

### 4. Check it works

Open your site and create a family. In the Tutor room, type "hi". The tutor should answer.

### 5. Before telling the public

- [ ] Finish `privacy.html` and `terms.html`: fill in every [bracket] and have them reviewed. Then remove the yellow "DRAFT" box.
- [ ] Check the laws for kids' apps where your users live. Examples: COPPA in the US (children under 13), and PIPEDA plus provincial privacy law in Canada. These cover how you get **parental consent**.
- [ ] Read Anthropic's usage policy and commercial terms. They include rules for apps that children use.
- [ ] Make sure your spend limit is set.

### 6. Get found on Google

1. Optionally, buy your own address and connect it in Netlify under **Domain management**. If you do, update `ALLOWED_ORIGIN` to match.
2. Go to **search.google.com/search-console**, add your site, and click **Request indexing**. It can take a few days to a few weeks to show up.
3. Share your link with schools, parent groups and social media.

---

## Good to know

- **Voice:** Read-aloud and the **Talk** button use the browser's own voice tools. The microphone works best in Chrome and Edge.
- **PDF worksheets:** These download like normal files.
- **Updating the app:** Edit `index.html` and push it to GitHub (option A), or run `netlify deploy --prod` again (option B).
