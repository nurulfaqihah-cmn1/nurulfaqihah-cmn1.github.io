# My portfolio: setup and editing guide

## A. Set up (one time)
1. **Account.** You already have `nurulfaqihah-cmn1`, so just sign in at github.com. (New account: click **Sign up**, then enter email, password and username, and verify your email.)
2. **Repository.** Click **+** (top right), then **New repository**. Name it exactly `nurulfaqihah-cmn1.github.io`. Choose **Public**. Tick **Add a README file**. Click **Create repository**.
3. **Unzip** the download on your computer and open the `portfolio` folder.
4. **Upload.** In the repository, click **Add file**, then **Upload files**. Select everything *inside* `portfolio` (not the folder itself) and drag it into the page. Wait for all files to list, then click **Commit changes**.
5. **Turn on Pages.** Click **Settings**, then **Pages** (left menu). Under **Source** choose **Deploy from a branch**. Choose **main** and **/ (root)**, then click **Save**.
6. **Find your link.** Wait a few minutes and refresh that page. Click **Visit site**. Your link is https://nurulfaqihah-cmn1.github.io

## B. Add a journal club post
1. Open `templates/new-post.md`, click the **Copy raw file** icon.
2. Go to the `_posts` folder, click **Add file**, then **Create new file**.
3. Name it like `2026-12-15-my-paper.md` (year-month-day-words, no spaces).
4. Paste, then change title, date and category (`journal-club`, `lab-notes` or `learning`). Write below the second `---`.
5. Click **Commit changes**. A post dated in the future will not show.

## C. Add a project
Same steps: copy `templates/new-project.md`, create a new file in `_projects` (like `my-project.md`). `order` sets the position. `featured: true` makes a wide card with an amber border.

## D. Replace your CV
Name your file exactly `cv.pdf`. Open the `assets` folder, click **Add file**, **Upload files**, drag it in, then **Commit changes**. It replaces the placeholder.

## E. Add photos, figures and videos
1. Open `assets/images`, then **Add file**, **Upload files**. Use simple names like `mfc-setup.jpg`.
2. Open a project file, click the pencil icon, and add: `![MFC setup](/assets/images/mfc-setup.jpg)`
3. To show it on the card too, remove the `#` before `image:` and put your file name.
4. For a video, upload to YouTube and paste its link: `[Watch the video](your-link)`

## F. Edit other text
- Name, bio, "Looking for", email, links: `_data/profile.yml`
- Experience and dates: `_data/experience.yml`

Click the pencil icon, edit, then **Commit changes**. Keep the quotes and the spaces at the start of lines.

## If something looks wrong
Click the **Actions** tab. A red cross means the last edit has a mistake, usually a missing quote or `---`. Open the file and fix it.

Before publishing research results, check that your supervisor or lab allows it.
