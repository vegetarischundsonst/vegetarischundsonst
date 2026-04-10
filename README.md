# Vegetarisch & Sonst

A bilingual (English/German) vegetarian recipe blog hosted on GitHub Pages.

**Live at:** [vegetarischundsonst.com](http://vegetarischundsonst.com)

---

## How to Add a New Recipe

1. Get your recipe HTML file (from Claude or build your own)
2. Put it in the `recipes/` folder
3. Open `index.html` and copy one of the `<a class="recipe-card">` blocks
4. Update the `href`, title, description, and meta — both EN and DE versions
5. Commit and push — the site updates automatically in ~1 minute

## File Structure

```
├── index.html                          ← Homepage with recipe grid
├── CNAME                               ← Custom domain config
├── recipes/
│   ├── mozzarella-and-ricotta.html     ← Your first recipe!
│   └── (future recipes go here)
└── README.md                           ← This file
```

## One-Time Setup: Connecting Your GoDaddy Domain

### Step 1: Create this GitHub repo
1. Go to [github.com](https://github.com) and sign up (free)
2. Click **New repository**
3. Name it anything (e.g., `vegetarischundsonst`)
4. Make it **Public**
5. Upload all these files (drag and drop works)

### Step 2: Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Select the **main** branch, root folder `/`
4. Click **Save**

### Step 3: Update GoDaddy DNS
1. Log in to [GoDaddy](https://dcc.godaddy.com)
2. Go to **My Products** → find your domain → **DNS**
3. **Delete** any existing A records and CNAME for `@` and `www`
4. Add these **four A records** (Type: A, Name: @):
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
5. Add one **CNAME record**:
   - Type: CNAME
   - Name: www
   - Value: `YOUR-GITHUB-USERNAME.github.io`
   - TTL: 1 hour
6. Wait 30 min to a few hours for DNS to propagate

### Step 4: Verify in GitHub
1. Back in your repo → **Settings** → **Pages**
2. Under **Custom domain**, type `vegetarischundsonst.com` and click **Save**
3. Check **Enforce HTTPS** once it becomes available (may take a few minutes)

That's it! Your site is live.
