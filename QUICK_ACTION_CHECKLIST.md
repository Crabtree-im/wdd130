# QUICK ACTION CHECKLIST - DO THIS NOW ⚡

## WHAT YOU NEED TO DO TO GET YOUR POINTS

**Timeline: Can be done TODAY in 1-2 hours**

---

## ❓ MISSING INFO

**I need lzurch3r's LAST NAME to create the repository names correctly**

Once you provide it, replace `[lastname]` below with their actual last name.

---

## 📋 STEP-BY-STEP CHECKLIST

### STEP 1: Create Repository 1 (Service Dog Site)
**Timeline: 5 minutes**

You have TWO options:

**OPTION A: If lzurch3r creates it**
- Send them this: "Can you create a GitHub repo named `wdd130-crabtree`? Then add me (Crabtree-im) as a collaborator?"
- Wait for them to send you the link

**OPTION B: If you create it (since they're not responding)**
1. ✅ Go to https://github.com/new
2. ✅ Repository name: `wdd130-crabtree`
3. ✅ Public: YES
4. ✅ Add README: YES
5. ✅ Click "Create repository"
6. ✅ Copy the clone URL

---

### STEP 2: Create Repository 2 (Exercise Habit Site)
**Timeline: 5 minutes**

1. ✅ Go to https://github.com/new
2. ✅ Repository name: `wdd130-[lastname]` (need their last name!)
   - Example: `wdd130-smith`
3. ✅ Public: YES
4. ✅ Add README: YES
5. ✅ Click "Create repository"
6. ✅ Copy the clone URL

---

### STEP 3: Clone First Repository
**Timeline: 5 minutes**

1. ✅ Open GitHub Desktop
2. ✅ File → Clone Repository
3. ✅ Select `wdd130-[lastname]` (the Exercise Habit one you just created)
4. ✅ Choose folder on your computer
5. ✅ Click "Clone"

---

### STEP 4: Add Exercise Habit Homepage
**Timeline: 10 minutes**

1. ✅ Navigate to the cloned folder on your computer
2. ✅ Create this folder structure:
   ```
   wdd130-[lastname]/
   ├── index.html
   └── styles/
       └── style.css
   ```

3. ✅ Copy the Exercise Habit HTML file:
   - FROM: `/Users/icrabtree/workspace/WDD130/exercise-habit-index.html`
   - TO: `wdd130-[lastname]/index.html`
   - **Rename it to `index.html` when you copy it**

4. ✅ Create `styles/style.css` and paste this basic CSS:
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
       background-color: #f9f9f9;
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
       color: white;
   }
   
   #logo_link {
       text-decoration: none;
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
       border-radius: 5px;
   }
   
   #hero-img {
       max-width: 100%;
       height: auto;
       margin-bottom: 20px;
       display: none;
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
       background: #fff;
       padding: 30px;
       margin-bottom: 30px;
       border-radius: 5px;
       text-align: center;
       border: 1px solid #ddd;
   }
   
   .card-icon {
       max-width: 100px;
       height: auto;
       margin-bottom: 15px;
       display: none;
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
   
   #background {
       display: none;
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
       display: none;
   }
   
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
   }
   ```

---

### STEP 5: Commit and Push
**Timeline: 5 minutes**

1. ✅ GitHub Desktop - You'll see files in "Changes"
2. ✅ Enter Commit message: "Add Exercise Habit homepage and styling"
3. ✅ Click "Commit to main"
4. ✅ Click "Push origin"

---

### STEP 6: Enable GitHub Pages
**Timeline: 5 minutes**

1. ✅ Go to GitHub website: https://github.com/Crabtree-im/wdd130-[lastname]
2. ✅ Click "Settings"
3. ✅ Click "Pages" (left menu)
4. ✅ Under "Build and Deployment":
   - Branch: main
   - Folder: / (root)
5. ✅ Click "Save"
6. ✅ Wait 2-3 minutes
7. ✅ You'll see the URL: `https://Crabtree-im.github.io/wdd130-[lastname]/`

---

### STEP 7: Repeat Steps 3-6 for Service Dog Site
**Timeline: 20 minutes**

Same process but for `wdd130-crabtree`:

1. ✅ Clone `wdd130-crabtree`
2. ✅ Copy Service Dog HTML:
   - FROM: `/Users/icrabtree/workspace/WDD130/service-dog-index.html`
   - TO: `wdd130-crabtree/index.html`
3. ✅ Add same `styles/style.css`
4. ✅ Commit: "Add Service Dog homepage"
5. ✅ Push origin
6. ✅ Enable GitHub Pages

---

### STEP 8: Get Your 4 URLs
**Timeline: 5 minutes**

After both are live, write down these 4 URLs:

1. Service Dog Live: `https://lzurch3r.github.io/wdd130-crabtree/`
2. Exercise Habit Live: `https://Crabtree-im.github.io/wdd130-[lastname]/`
3. Service Dog Repo: `https://github.com/lzurch3r/wdd130-crabtree`
4. Exercise Habit Repo: `https://github.com/Crabtree-im/wdd130-[lastname]`

---

### STEP 9: Create Submission Report
**Timeline: 10 minutes**

Write a simple report like this:

```
WEEK 11 PROGRESS REPORT - HTML STRUCTURE

Ian Crabtree - WDD 130 Team Project
December 2, 2026

TEAM MEMBERS:
- Ian Crabtree (@Crabtree-im)
- lzurch3r

WORK COMPLETED:

CLIENT ROLE (Service Dog Site):
✓ Site plan previously submitted
✓ Requesting confirmation from lzurch3r on homepage progress

LEAD DEVELOPER ROLE (Exercise Habit Site):
✓ Created GitHub repository: wdd130-[lastname]
✓ Created homepage HTML structure with:
  - Header and navigation
  - Hero section
  - 3 feature cards
  - Footer
✓ Added CSS styling
✓ Enabled GitHub Pages
✓ Site is live and working

JUNIOR DEVELOPER ROLE:
✓ Waiting for assignment of subpages to code for Exercise Habit site

4 REQUIRED URLS:
1. https://lzurch3r.github.io/wdd130-crabtree/
2. https://Crabtree-im.github.io/wdd130-[lastname]/
3. https://github.com/lzurch3r/wdd130-crabtree
4. https://github.com/Crabtree-im/wdd130-[lastname]

NEXT STEPS:
- Code subpage assignments
- Add more detailed styling
- Coordinate with team on final touches
```

---

## ⏱️ TOTAL TIME REQUIRED: 1-2 HOURS

That's it! You'll have:
- ✅ 2 GitHub repositories
- ✅ 2 working homepages
- ✅ GitHub Pages enabled on both
- ✅ 4 URLs for submission
- ✅ Ready to submit for points

---

## 🚀 WHAT HAPPENS NEXT

After you submit:
1. Instructor sees your homepages are created
2. You get points for Lead Developer work
3. You can then work on subpages

You can do all of this TODAY and be ready to submit by end of day.

---

## ⚠️ WHAT I STILL NEED

**What is lzurch3r's last name?**

Once you tell me, I can give you the exact repository names. For now, replace `[lastname]` with their actual last name in all the steps above.

---

**ACTION ITEM:** Tell me lzurch3r's last name and get started on these steps!

