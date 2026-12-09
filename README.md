# Shared To-Do List

A simple to-do list that several people can share. Tasks are stored in a free
[Firebase](https://firebase.google.com) Firestore database, so everyone who
opens the page sees the same list, and changes show up live.

It's a single `index.html` file (HTML, CSS and JavaScript) with no build step.
It's hosted for free on GitHub Pages.

> ⚠️ **No sign-in:** anyone who has the link can view and edit the list.
> Only share the link with people you trust, and don't put private
> information in tasks.

---

## Part 1: Set up Firebase (about 10 minutes)

1. Go to <https://console.firebase.google.com> and sign in with a Google account.
2. Click **Create a project** (or **Add project**). Give it a name such as `shared-todo`.
   You can turn off Google Analytics, since it isn't needed.
3. **Create the database:**
   - In the left menu, open **Build → Firestore Database** and click **Create database**.
   - Pick a location near you.
   - Choose **Start in production mode**. You'll set the rules in step 4.
4. **Set the security rules:** open the **Rules** tab, replace everything with
   the following, and click **Publish**:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /tasks/{taskId} {
         allow read, delete: if true;
         allow create, update: if request.resource.data.text is string
                               && request.resource.data.text.size() <= 200;
       }
     }
   }
   ```
   These rules let anyone use the `tasks` list, with tasks limited to 200
   characters, and block access to everything else.
5. **Register the web app:**
   - Click the ⚙️ gear next to **Project Overview**, then **Project settings**.
   - Under **Your apps**, click the **`</>`** (Web) icon.
   - Give it a nickname, leave "Firebase Hosting" unticked, and click **Register app**.
   - You'll see a `firebaseConfig = { ... }` block. Copy those values.
6. Open `index.html`, find the block marked **STEP 1** near the top of the
   `<script>`, and replace the `PASTE_...` values with yours.

Double-click `index.html` to test. The status line should say
**"Live: changes sync for everyone"** with a green dot.

> The Firebase config values aren't secret. They identify your project, and
> the security rules above control what people can do. It's fine for them to
> be public on GitHub.

---

## Part 2: Host it on GitHub Pages

1. Create a new **public** repository on GitHub, for example `todo-app`.
2. Push this folder to it:
   ```bash
   git init
   git add .
   git commit -m "Add shared to-do list app"
   git branch -M main
   git remote add origin https://github.com/<your-username>/todo-app.git
   git push -u origin main
   ```
3. On GitHub, open the repo and go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
   Then pick the branch `main` and the folder `/ (root)`, and click **Save**.
5. After a minute or two, your app is live at:
   `https://<your-username>.github.io/todo-app/`

Send that link to the person you're sharing with. You'll both see the same list.
