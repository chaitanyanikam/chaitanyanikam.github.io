# Chaitanya Nikam portfolio

The site is two files: `index.html` and your portrait, `photo.jpg`. There is nothing to install or build.
To change the portrait, replace `photo.jpg` with another upright 4:5 picture of the same name.

## Put it online with GitHub Pages

1. Sign in to GitHub and create a new **public** repository named `YOUR-USERNAME.github.io`
   (use your exact GitHub username).
2. Open the repository, choose **Add file > Upload files**, drop in both `index.html` and `photo.jpg`, and commit.
3. Open **Settings > Pages**. Under "Build and deployment", choose **Deploy from a branch**,
   then branch `main` and folder `/ (root)`, and save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io`.

To change something later, edit `index.html` on GitHub and commit.

## Reviews

### Out of the box: by email
"Send review" opens the visitor's email app with the review filled in, addressed to you.
To show a review, find `const REVIEWS = [];` in `index.html` and add it:

```js
const REVIEWS = [
  { name: "Full name", role: "Role, Company", stars: 5, text: "What they wrote" }
];
```

### Optional: collected on the site, shown after you approve
This uses Firebase Firestore, which has a free tier.

1. At https://console.firebase.google.com create a project, then create a **Firestore Database**
   (production mode, database ID `(default)`).
2. In the **Rules** tab, paste this and publish:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /reviews/{id} {
      allow read: if resource.data.approved == true;
      allow create: if request.resource.data.keys().hasOnly(['name','role','text','stars','approved'])
        && request.resource.data.approved == false
        && request.resource.data.name is string && request.resource.data.name.size() > 0 && request.resource.data.name.size() <= 60
        && request.resource.data.role is string && request.resource.data.role.size() <= 80
        && request.resource.data.text is string && request.resource.data.text.size() > 0 && request.resource.data.text.size() <= 400
        && request.resource.data.stars is int && request.resource.data.stars >= 1 && request.resource.data.stars <= 5;
    }
  }
}
```

3. In **Project settings** add a Web app, then copy its `projectId` and `apiKey` into
   `REVIEWS_DB` near the end of `index.html`. This web key is meant to be public; the rules above
   are what protect the data.
4. New reviews appear in Firestore under `reviews`. Change `approved` to `true` to show one on
   the site, or delete it.
