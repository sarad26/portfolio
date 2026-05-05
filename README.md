Good—you’re not asking “how,” you’re asking to **lock the muscle memory**. I’ll give you the exact sequence, but also where people mess up so you don’t blindly copy.

---

# 🔹 Step 1: Initialize Git (Local Folder)

Go to your project folder:

```bash
cd your-portfolio-folder
```

Initialize Git:

```bash
git init
```

👉 Reality check:
If you forget this, nothing else works. Half the “why GitHub not updating?” issues start here.

---

# 🔹 Step 2: Add & Commit Files

```bash
git add .
```

```bash
git commit -m "Initial portfolio commit"
```

👉 Don’t be lazy with commit messages in real projects.
For interview, say: *“I follow meaningful commits for traceability.”*

---

# 🔹 Step 3: Create Repo in GitHub

* Go to GitHub
* Click **New Repository**
* Give name: `portfolio`
* **DO NOT** add README (important)

👉 Why?
If you add README, you’ll get merge conflict later (rookie mistake).

---

# 🔹 Step 4: Connect Local → GitHub

Copy repo URL and run:

```bash
git remote add origin https://github.com/your-username/portfolio.git
```

Verify:

```bash
git remote -v
```

---

# 🔹 Step 5: Push Code

```bash
git branch -M main
```

```bash
git push -u origin main
```

👉 If this fails:

* Check authentication (GitHub token, not password)
* Check branch mismatch (`master` vs `main`)

---

# 🔹 Step 6: Verify GitHub

Open repo → your code should be there.

If not:

* You pushed wrong branch
* Or wrong repo URL

---

# 🔹 Step 7: Deploy using Vercel

Now the easy part.

### 1. Go to Vercel

* Login using GitHub

### 2. Import Project

* Click **Add New → Project**
* Select your repo

### 3. Configure

* Framework: **Other (Static)** or auto-detect
* Build: leave empty (HTML/CSS project)

### 4. Deploy

* Click **Deploy**

👉 Within seconds, you get:

```
https://your-project.vercel.app
```

---

# 🔹 Step 8: Add Free Custom Domain (Optional)

In Vercel:

* Go to Project → Settings → Domains
* Add domain like:

  * `yourname.vercel.app` (free default)
  * Or custom domain if you buy later

👉 Brutal truth:
“Free domain” = subdomain.
Real domain (like `.com`) = paid.

---

# 🔹 Step 9: Update Deployment (Future Changes)

Whenever you update:

```bash
git add .
git commit -m "Updated UI"
git push
```

👉 Vercel auto-deploys. No manual work.

---

# ⚠️ Common Mistakes (Interview Gold)

If you say these, interviewer knows you’ve *actually worked*:

* “I once pushed to wrong branch and deployment didn’t trigger.”
* “I handled merge conflicts due to README auto-init.”
* “I debugged Vercel build failures due to wrong root directory.”
* “I use `.gitignore` to avoid pushing node_modules.”

---

# 🔥 Minimal `.gitignore` (for you)

Create file:

```bash
touch .gitignore
```

Add:

```
node_modules/
.env
dist/
```

---

# 🧠 Final Reality Check

This entire flow is **not DevOps**.
It’s **basic developer hygiene**.

If you want to stand out in interview:

* Mention CI/CD
* Mention environment configs
* Mention build pipelines

---

If you want next level, ask me:
👉 I’ll show you how to add **custom domain + analytics + SEO + performance optimization** so your portfolio actually looks senior-level, not just “hosted HTML.”
