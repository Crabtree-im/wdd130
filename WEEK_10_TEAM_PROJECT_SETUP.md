# Week 10: Team Project Setup & GitHub Configuration
**WDD 130 - Group Project: GitHub Setup and Website Publishing**

---

## 📋 YOUR THREE ROLES THIS SEMESTER

### Role 1: **CLIENT** 
- You are hiring 3 developers to build YOUR personal website
- Your site: **[Dry Oar White Water Rafting]** (or your personal site topic)
- Responsibility: Provide site plan & content to your Lead Developer

### Role 2: **LEAD DEVELOPER**
- You are building the homepage for a client
- Client: **[TBD - See Team List]**
- Repository Name: `wdd130-[clientlastname]`
- Responsibility: GitHub setup, homepage coding, team management

### Role 3: **JUNIOR DEVELOPER** (2 assignments)
- You are coding subpages for 2 different clients
- Project 1: **[TBD - See Team List]**
- Project 2: **[TBD - See Team List]**
- Responsibility: Code assigned subpages

---

## 📋 MASTER TASK CHECKLIST

### WEEK 10 - SETUP PHASE

#### ✅ STEP 1: Team Contact Information
**Timeline: ASAP (This week)**

**AS CLIENT:**
- [ ] Hire your lead developer (contact them)
- [ ] Establish preferred communication method (email, text, Discord, etc.)
- [ ] Send site plan and wireframes to lead developer

**AS LEAD DEVELOPER:**
- [ ] Contact your client to confirm
- [ ] Exchange communication information
- [ ] Get client's GitHub username
- [ ] Request site plan and content from client

**AS JUNIOR DEVELOPER:**
- [ ] Contact both lead developers (the 2 people you work for)
- [ ] Give them YOUR GitHub username
- [ ] Ask which pages you'll be coding
- [ ] Request repository access

---

#### ✅ STEP 2: Create GitHub Repository (Lead Developer Only)

**Timeline: This week**

Steps:
1. [ ] Log into GitHub.com
2. [ ] Click "+" icon → Select "New Repository"
3. [ ] Repository Name: `wdd130-[clientlastname]`
   - Example: `wdd130-smith`
   - **YOUR CLIENT'S LAST NAME:** [____________]
4. [ ] Set to Public
5. [ ] Check "Add a README file"
6. [ ] Click "Create Repository"
7. [ ] Repository URL: https://github.com/[yourusername]/wdd130-[clientlastname]

**RECORD YOUR REPOSITORY URL:**
```
https://github.com/[yourusername]/wdd130-[clientlastname]
```

---

#### ✅ STEP 3: Clone Repository (All Team Members)

**Timeline: This week**

**Using GitHub Desktop:**
1. [ ] Open GitHub Desktop
2. [ ] File → Clone Repository
3. [ ] Find and select your repository
4. [ ] Choose local folder location
5. [ ] Click Clone
6. [ ] Repository now exists on your computer

**Local Path Should Be:**
```
[Your Computer]/[Chosen Folder]/wdd130-[clientlastname]/
```

---

#### ✅ STEP 4: Create Initial Homepage (Lead Developer Only)

**Timeline: This week**

Create `index.html` with starter HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[Client Name] - [Site Topic]</title>
    <link rel="stylesheet" href="styles/style.css">
</head>
<body>
    <header>
        <nav>
            <a href="index.html">Home</a>
            <a href="page2.html">Page 2</a>
            <a href="page3.html">Page 3</a>
        </nav>
    </header>
    
    <main>
        <h1>Welcome to [Client Name]'s Website</h1>
        <p>Under Construction</p>
    </main>
    
    <footer>
        <p>&copy; 2024 [Client Name]. All rights reserved.</p>
    </footer>
</body>
</html>
```

Tasks:
- [ ] Create `index.html` in repository root
- [ ] Add client's name and site topic to title and h1
- [ ] Save file

---

#### ✅ STEP 5: Commit & Push Changes

**Timeline: This week**

**Using GitHub Desktop:**
1. [ ] Open GitHub Desktop
2. [ ] Notice `index.html` appears in changed files
3. [ ] Enter Summary: `Add initial homepage`
4. [ ] Click "Commit to main"
5. [ ] Click "Push Origin"
6. [ ] File is now on GitHub

---

#### ✅ STEP 6: Enable GitHub Pages

**Timeline: This week**

**On GitHub.com:**
1. [ ] Go to your repository
2. [ ] Click "Settings"
3. [ ] Select "Pages" from left menu
4. [ ] Under "Build and Deployment":
   - Source: "Deploy from a branch"
   - Branch: "main"
   - Folder: "/" (root)
5. [ ] Click "Save"
6. [ ] Wait 2-3 minutes for deployment
7. [ ] Visit your site URL to confirm it's live

**YOUR LIVE SITE URL:**
```
https://[yourusername].github.io/wdd130-[clientlastname]/
```

---

#### ✅ STEP 7: Add Team Members (Lead Developer Only)

**Timeline: This week**

**Collect GitHub Usernames:**
- [ ] Junior Developer #1: GitHub username = **[____________]**
- [ ] Junior Developer #2: GitHub username = **[____________]**

**On GitHub.com:**
1. [ ] Go to your repository
2. [ ] Click "Settings"
3. [ ] Select "Collaborators" from left menu
4. [ ] Click "Add People"
5. [ ] Enter first junior developer's GitHub username
6. [ ] Repeat for second junior developer
7. [ ] Click "Send Invitations"
8. [ ] Junior developers will receive invitations via email/GitHub

---

#### ✅ STEP 8: Accept Invitations (All Team Members)

**Timeline: When you receive invitation**

Steps:
1. [ ] Check GitHub notifications or email
2. [ ] Click link to repository invitation
3. [ ] Click "Accept Invitation"
4. [ ] You can now clone and work on repository

---

#### ✅ STEP 9: Create Subpages (Junior Developers)

**Timeline: After accepting invitation & getting assignment**

For EACH assigned page:

1. [ ] Ask Lead Developer which pages to code
   - Page name: **[____________]**
   - Page name: **[____________]**

2. [ ] Create HTML file (e.g., `page2.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[Page Name] - [Client Site]</title>
    <link rel="stylesheet" href="styles/style.css">
</head>
<body>
    <header>
        <nav>
            <a href="index.html">Home</a>
            <a href="page2.html">Page 2</a>
            <a href="page3.html">Page 3</a>
        </nav>
    </header>
    
    <main>
        <h1>[Page Name]</h1>
        <p>Content coming soon...</p>
    </main>
    
    <footer>
        <p>&copy; 2024 [Client Name]. All rights reserved.</p>
    </footer>
</body>
</html>
```

3. [ ] Save file with correct name
4. [ ] Commit in GitHub Desktop: "Add [Page Name] page"
5. [ ] Push Origin

---

## 📱 DAILY WORKFLOW

**Every time you work on the project:**

**Before starting:**
1. [ ] Open GitHub Desktop
2. [ ] Pull Origin (get latest changes from team)

**While working:**
1. [ ] Edit files in VS Code
2. [ ] Save files
3. [ ] Test in browser

**After finishing:**
1. [ ] GitHub Desktop - See changed files
2. [ ] Enter clear commit message
3. [ ] Click "Commit to main"
4. [ ] Click "Push Origin"
5. [ ] Done!

**Example Commit Messages:**
- "Add initial homepage"
- "Create page 2 structure"
- "Add styling to home page"
- "Update navigation links"

---

## 🔗 IMPORTANT LINKS

**Your GitHub Account:**
- URL: `https://github.com/[yourusername]`

**YOUR CLIENT SITE (As Lead Developer):**
- Repository: `https://github.com/[yourusername]/wdd130-[clientlastname]`
- Live Site: `https://[yourusername].github.io/wdd130-[clientlastname]/`

**SITES YOU'RE WORKING ON (As Junior Developer #1):**
- Repository: `https://github.com/[lead-dev-username]/wdd130-[clientlastname]`
- Live Site: `https://[lead-dev-username].github.io/wdd130-[clientlastname]/`

**SITES YOU'RE WORKING ON (As Junior Developer #2):**
- Repository: `https://github.com/[lead-dev-username]/wdd130-[clientlastname]`
- Live Site: `https://[lead-dev-username].github.io/wdd130-[clientlastname]/`

---

## 📊 PROGRESS REPORT TEMPLATE

**When you're ready to submit Week 10 report, include:**

```
WEEK 10 PROGRESS REPORT
=======================

CLIENT ROLE:
- My personal site topic: [____________]
- Lead Developer I hired: [____________] (@[GitHub])
- Junior Developers on my team: 
  - [____________] (@[GitHub])
  - [____________] (@[GitHub])
- Contact method established: [____________]
- Site plan sent to lead developer: Yes / No

LEAD DEVELOPER ROLE:
- Client I'm developing for: [____________]
- Client's GitHub username: [____________]
- Repository created: wdd130-[clientlastname]
- Repository URL: [____________]
- Junior developers added: 
  - [____________] (@[GitHub])
  - [____________] (@[GitHub])
- Initial index.html created: Yes / No
- GitHub Pages enabled: Yes / No
- Live site URL: [____________]

JUNIOR DEVELOPER ROLE #1:
- Lead developer I work for: [____________] (@[GitHub])
- Client site: [____________]
- Repository: [____________]
- Pages I'm coding: [____________], [____________]
- Invitation accepted: Yes / No
- Initial page files created: Yes / No

JUNIOR DEVELOPER ROLE #2:
- Lead developer I work for: [____________] (@[GitHub])
- Client site: [____________]
- Repository: [____________]
- Pages I'm coding: [____________], [____________]
- Invitation accepted: Yes / No
- Initial page files created: Yes / No

NEXT STEPS:
- [What needs to happen next for each project]
```

---

## 🎯 SUBMISSION CHECKLIST

Before submitting Week 10 report, verify:

- [ ] All team member contact info exchanged
- [ ] Lead Developer repository created
- [ ] GitHub Pages enabled and live site URL working
- [ ] Junior developers added as collaborators
- [ ] All team members accepted invitations
- [ ] Initial HTML files created for all pages
- [ ] All files committed and pushed to GitHub
- [ ] Progress report includes all 4 URLs (3 live sites + 1 for each role context)

---

## 📝 NOTES

**Remember:**
- Do NOT give the client access to the repository (Developers only!)
- Do pull from origin before every work session
- Do push to origin after every work session
- Use clear, descriptive commit messages
- Keep communication open with your team
- If someone doesn't respond, follow up after 2-3 days

**GitHub Desktop Workflow is Essential:**
- Pull → Edit → Commit → Push
- Never commit directly in browser GitHub
- Always use GitHub Desktop for file management

---

Generated: Week 10 Setup Guide
Status: Ready to implement
Next: Contact your team and begin setup
