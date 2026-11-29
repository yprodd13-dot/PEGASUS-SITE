# PEGASUS — setup

## 1. Put it online (GitHub Pages)
1. Make a new GitHub repo (e.g. `PEGASUS-SITE`).
2. Upload `index.html` and the `admin` folder.
3. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Custom domain: add it in the same Pages screen, then point your domain's DNS at GitHub (same as you did for sul4ever.xyz).

## 2. Create your admin account
1. Open `yourdomain.com/#admin` (or `yourdomain.com/admin`).
2. The first time, it asks you to create the owner account (8+ character password).
3. Do step 3 straight away so your account is saved to the live site.

## 3. Connect publishing (one time per device)
1. GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token.
2. Repository access: only your PEGASUS repo. Permissions: Contents → Read and write.
3. In the admin panel → Publish tab: fill in your GitHub username, repo name, paste the token, press Test connection, then Publish live.
   The token stays on that device only. It is never put on the website.

## 4. Add coworkers
- Admin → Accounts → Add a team member (Editor or Owner), then Publish.
- To publish changes themselves, a coworker needs their own token: add them as a collaborator on the repo
  (repo Settings → Collaborators) and they make a fine-grained token the same way.
- Without a token they can still edit and use Backup → Download, then send you the file to restore and publish.

## Getting into the admin panel
- `yourdomain.com/#admin` or `yourdomain.com/admin`
- Type `pgadmin` on your keyboard on any page
- Triple-click the copyright line in the footer

## Good to know
- Edits show instantly behind the panel and are saved as a draft on that device. Visitors see them after Publish (about 1 minute).
- Uploaded images and audio are sent to `assets/uploads/` in your repo when you publish.
- Undo / redo: Ctrl+Z / Ctrl+Shift+Z (or the arrows at the top of the panel).
- Passwords are stored as salted PBKDF2 hashes in `content.json`. Use strong passwords: the real lock on your site is the GitHub token, because nothing changes live without it.
