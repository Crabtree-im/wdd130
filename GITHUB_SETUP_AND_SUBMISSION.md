# GITHUB SETUP & SUBMISSION GUIDE
## Week 11: HTML Structure Creation

**Ian Crabtree & lzurch3r Team Project**  
**Date:** December 2, 2026

---

## 📋 YOUR SITUATION

**You are:**
- CLIENT for Service Dog Law & Support site (lead dev: lzurch3r)
- LEAD DEVELOPER for Exercise Habit Builder site (client: lzurch3r)
- JUNIOR DEVELOPER for lzurch3r's site (also needs subpages)

Since lzurch3r isn't actively responding, you need to do the work to get credit.

---

## 🎯 STEP 1: CREATE TWO GITHUB REPOSITORIES

You need to create 2 repositories on GitHub:

### Repository 1: YOUR Service Dog Site (lzurch3r creates this)
**BUT SINCE THEY'RE NOT RESPONDING, YOU MIGHT NEED TO CREATE IT**
- **Repository Name:** `wdd130-crabtree`
- **Created by:** Ideally lzurch3r (but you can create if needed)
- **GitHub URL:** `https://github.com/lzurch3r/wdd130-crabtree`
- **Live Site URL:** `https://lzurch3r.github.io/wdd130-crabtree/`

### Repository 2: lzurch3r's Exercise Habit Site (YOU create this)
- **Repository Name:** `wdd130-zurch` (or their last name)
- **Created by:** You (Crabtree-im)
- **GitHub URL:** `https://github.com/Crabtree-im/wdd130-zurch`
- **Live Site URL:** `https://Crabtree-im.github.io/wdd130-zurch/`

---

## 🚀 STEP 2: CREATE GITHUB REPOSITORIES (DETAILED STEPS)

### REPOSITORY 1: FOR YOUR SERVICE DOG SITE
**If lzurch3r creates it:**
1. They go to https://github.com/new
2. Repository name: `wdd130-crabtree`
3. Description: "Service Dog Law & Support Website"
4. Set to PUBLIC
5. Check "Add a README file"
6. Click "Create repository"
7. They add you (Crabtree-im) as collaborator

**If YOU need to create it (since they're not responding):**
1. Go to https://github.com/new
2. Repository name: `wdd130-crabtree`
3. Description: "Service Dog Law & Support Website - Ian Crabtree's Personal Site"
4. Set to PUBLIC
5. Check "Add a README file"
6. Click "Create repository"
7. Copy the HTTPS clone URL

---

### REPOSITORY 2: FOR EXERCISE HABIT SITE (YOU CREATE THIS)
1. Go to https://github.com/new
2. Repository name: `wdd130-zurch` (or confirm lzurch3r's last name first)
3. Description: "Exercise Habit Builder - Beginner-Friendly Fitness Website"
4. Set to PUBLIC
5. Check "Add a README file"
6. Click "Create repository"
7. Add lzurch3r (lzurch3r) as a collaborator:
   - Settings → Collaborators → Add people → Type "lzurch3r"

---

## 📂 STEP 3: CLONE REPOSITORIES & ADD HTML FILES

### FOR EXERCISE HABIT SITE (Repository 2):

**1. Clone the repository:**
   - Open GitHub Desktop
   - File → Clone Repository
   - Find `wdd130-zurch`
   - Choose local folder location
   - Click Clone

**2. Add the homepage HTML:**
   - Create folder structure:
     ```
     wdd130-zurch/
     ├── index.html
     └── styles/
         └── style.css
     ```

   - Copy this file to `index.html` in the repo:
     **Use:** `/Users/icrabtree/workspace/WDD130/exercise-habit-index.html`
     (Rename it to `index.html` when you put it in the repo)

**3. Create basic CSS file:**
   - Create `styles/style.css` with basic styling

**4. Commit and push:**
   - GitHub Desktop → Commit → "Add initial homepage and structure"
   - Push Origin

---

### FOR SERVICE DOG SITE (Repository 1):

**Same process:**
1. Clone or access repository
2. Add `index.html` using the Service Dog file
3. Create `styles/style.css`
4. Commit: "Add initial homepage"
5. Push Origin

---

## 🌐 STEP 4: ENABLE GITHUB PAGES

**For BOTH repositories:**

1. Go to repository on GitHub
2. Click "Settings"
3. Click "Pages" (left menu)
4. Under "Build and Deployment":
   - Branch: `main`
   - Folder: `/` (root)
5. Click "Save"
6. Wait 2-3 minutes
7. Your live site URLs will appear:
   - Service Dog: `https://lzurch3r.github.io/wdd130-crabtree/`
   - Exercise Habit: `https://Crabtree-im.github.io/wdd130-zurch/`

---

## 📝 HTML FILES YOU HAVE READY

### Service Dog Homepage
- **File:** `/Users/icrabtree/workspace/WDD130/service-dog-index.html`
- **Rename to:** `index.html`
- **Place in:** `wdd130-crabtree/` repository
- **Contains:**
  - Header with logo and navigation
  - Hero section with call-to-action
  - 3 feature cards (Laws, Stories, Guide)
  - Info section
  - Footer with social links

### Exercise Habit Homepage
- **File:** `/Users/icrabtree/workspace/WDD130/exercise-habit-index.html`
- **Rename to:** `index.html`
- **Place in:** `wdd130-zurch/` repository
- **Contains:**
  - Header with logo and navigation
  - Hero section with call-to-action
  - 3 feature cards (Beginner-Friendly, Routines, Tips)
  - Info section
  - Footer with social links

---

## 🎨 STEP 5: CREATE BASIC CSS STYLING

**Create file:** `styles/style.css`

**Minimum CSS to make it work:**
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    color: #333;
}

#content {
    max-width: 1200px;
    margin: 0 auto;
}

header {
    background-color: #2c3e50;
    color: white;
    padding: 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header nav a {
    color: white;
    text-decoration: none;
    margin: 0 15px;
}

header nav a:hover {
    color: #3498db;
}

.logo {
    font-size: 24px;
    font-weight: bold;
}

main {
    padding: 40px 20px;
}

#hero {
    background-color: #3498db;
    color: white;
    padding: 40px;
    text-align: center;
    margin-bottom: 40px;
}

#hero-img {
    max-width: 100%;
    height: auto;
    margin-bottom: 20px;
}

.home-title {
    font-size: 36px;
    margin-bottom: 10px;
}

.explore-btn, .join-btn {
    background-color: #e74c3c;
    color: white;
    padding: 12px 30px;
    text-decoration: none;
    border-radius: 5px;
    display: inline-block;
    margin-top: 20px;
}

.explore-btn:hover, .join-btn:hover {
    background-color: #c0392b;
}

.feature-card {
    background: #f9f9f9;
    padding: 30px;
    margin-bottom: 30px;
    border-radius: 5px;
    text-align: center;
}

.card-icon {
    max-width: 100px;
    height: auto;
    margin-bottom: 15px;
}

.card-link {
    color: #3498db;
    text-decoration: none;
    font-weight: bold;
}

.card-link:hover {
    text-decoration: underline;
}

.info-section {
    background-color: #ecf0f1;
    padding: 40px;
    margin: 40px 0;
    border-radius: 5px;
    text-align: center;
}

footer {
    background-color: #2c3e50;
    color: white;
    text-align: center;
    padding: 20px;
    margin-top: 40px;
}

footer a {
    color: #3498db;
    text-decoration: none;
}

footer a:hover {
    text-decoration: underline;
}

.social {
    margin: 15px 0;
}

.social img {
    width: 30px;
    height: 30px;
    margin: 0 10px;
}

/* Responsive */
@media (max-width: 768px) {
    header {
        flex-direction: column;
    }
    
    header nav {
        margin-top: 20px;
    }
    
    .home-title {
        font-size: 24px;
    }
    
    .feature-card {
        margin-bottom: 20px;
    }
}
```

---

## ✅ YOUR SUBMISSION CHECKLIST

Before submitting your Week 11 report:

- [ ] Created `wdd130-crabtree` repository (or have access)
- [ ] Created `wdd130-zurch` repository
- [ ] Added `index.html` to both repositories
- [ ] Created `styles/style.css` in both repositories
- [ ] Committed and pushed to GitHub
- [ ] Enabled GitHub Pages on both repos
- [ ] Verified live URLs work
- [ ] Updated README files with site URLs

---

## 📊 YOUR 4 REQUIRED SUBMISSION URLS

**For your Week 11 progress report, include these 4 URLs:**

1. **Service Dog Site (Live):**
   ```
   https://lzurch3r.github.io/wdd130-crabtree/
   ```

2. **Exercise Habit Site (Live):**
   ```
   https://Crabtree-im.github.io/wdd130-zurch/
   ```

3. **Service Dog Repository:**
   ```
   https://github.com/lzurch3r/wdd130-crabtree
   ```

4. **Exercise Habit Repository:**
   ```
   https://github.com/Crabtree-im/wdd130-zurch
   ```

---

## 📝 WEEK 11 SUBMISSION REPORT TEMPLATE

```
WEEK 11 PROGRESS REPORT - HTML STRUCTURE CREATION
==================================================

Ian Crabtree - WDD 130 Team Project
Date: December 2-5, 2026

TEAM MEMBERS:
- Ian Crabtree (@Crabtree-im)
- lzurch3r

==== CLIENT ROLE: Service Dog Law & Support Site ====
Lead Developer: lzurch3r
Repository: wdd130-crabtree
Live Site URL: https://lzurch3r.github.io/wdd130-crabtree/
HTML Homepage: ✓ Created
Status: Waiting for confirmation from client contact

==== LEAD DEVELOPER ROLE: Exercise Habit Builder Site ====
Client: lzurch3r
Repository: wdd130-zurch
Live Site URL: https://Crabtree-im.github.io/wdd130-zurch/
HTML Homepage: ✓ Created with:
  - Header and navigation menu
  - Hero section with call-to-action
  - 3 feature cards (Beginner-Friendly, Routines, Tips)
  - Info section explaining the site
  - Footer with links and social media
CSS Styling: ✓ Created
GitHub Pages: ✓ Enabled

==== JUNIOR DEVELOPER ROLE: Exercise Habit Builder Subpages ====
Lead Developer: lzurch3r
Pages to code: Getting Started, Routines (or other assigned)
Status: Waiting for assignment confirmation

==== 4 REQUIRED URLs ====
1. Service Dog Site: https://lzurch3r.github.io/wdd130-crabtree/
2. Exercise Habit Site: https://Crabtree-im.github.io/wdd130-zurch/
3. Service Dog Repo: https://github.com/lzurch3r/wdd130-crabtree
4. Exercise Habit Repo: https://github.com/Crabtree-im/wdd130-zurch

==== WHAT WAS CHANGED/CREATED ====
✓ Created Exercise Habit homepage HTML structure
✓ Created Service Dog homepage HTML structure
✓ Added CSS styling for both sites
✓ Enabled GitHub Pages on both repositories
✓ Verified live URLs are working

==== NEXT STEPS ====
- Create subpage HTML files
- Add more detailed styling
- Coordinate with junior developers on page assignments
```

---

## 🔍 HOW TO TEST YOUR SITES

After enabling GitHub Pages:

1. Wait 2-3 minutes for GitHub to build the site
2. Visit the live URL in your browser
3. Check that:
   - Page loads properly
   - Navigation menu displays
   - Hero section shows
   - Feature cards display
   - Footer appears
   - All links are clickable

---

## ⚠️ IMPORTANT NOTES

✅ **What to do:**
- Commit frequently with clear messages
- Push to GitHub after every edit
- Pull before starting work
- Verify URLs work before submitting

❌ **What NOT to do:**
- Don't edit files directly in GitHub website
- Don't skip the CSS file (it won't look right)
- Don't forget to enable GitHub Pages
- Don't forget to commit and push

---

## 🆘 IF YOU GET STUCK

**Repository won't create?**
- Check you're logged into GitHub
- Try a different repository name
- Make sure it's set to PUBLIC

**GitHub Pages won't work?**
- Make sure you have index.html in root directory
- Wait full 3-5 minutes after enabling Pages
- Check Settings > Pages again - it should show a URL

**HTML files not showing?**
- Make sure files are named exactly `index.html`
- Commit and push the files
- Refresh the browser (Ctrl+Shift+R or Cmd+Shift+R)

---

## 🎯 PRIORITY ORDER

**Do this in this order:**

1. ✅ Create both repositories (TODAY)
2. ✅ Clone repositories to your computer (TODAY)
3. ✅ Add index.html files (TODAY)
4. ✅ Add CSS files (TODAY)
5. ✅ Commit and push (TODAY)
6. ✅ Enable GitHub Pages (TODAY)
7. ✅ Verify URLs work (TODAY)
8. ✅ Submit report with 4 URLs (BY DEADLINE)

---

**Status:** Ready to execute  
**Timeline:** Can be completed in 1-2 hours  
**Files Ready:** ✅ HTML files prepared  
**Next Action:** Create GitHub repositories NOW

