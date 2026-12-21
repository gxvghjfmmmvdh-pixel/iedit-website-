# iEdit Website

## Files
- `index.html`: the website homepage
- `iEdit.apk`: the Android app package used by the download buttons
- `assets/icon.svg`: website icon

## Publish for free with GitHub Pages (from Android)
1. Sign in at https://github.com/
2. Create a new **public** repository, for example `iedit-website`.
3. Upload the contents of this folder to the repository root (not the ZIP itself).
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish the site. The address will look like:
   `https://YOUR-USERNAME.github.io/iedit-website/`

## Updating the app later
Replace `iEdit.apk` with the new APK, keeping the exact same filename, then commit the change.
The download buttons will automatically point to the new file.

## Before publishing
- Check that the APK is the final version you intend to distribute.
- Add your support email or social links if you want people to contact you.
- Only publish the APK if you own it or have permission to distribute it.
