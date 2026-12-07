# WWII Museum Guide: Old House Vineyards

A free website visitors open on their phones. They point the camera at a piece on the wall, and its label and story pop up. No app or account is needed.

## What's in this folder

- **index.html** is the visitor page (camera scanner, labels, and a "Browse the collection" list).
- **admin.html** is the staff page, where you add pieces with photos and information.
- **collection.json** holds every piece. It starts empty.
- **logo.png** (optional) is the vineyard's logo. Add it, and it appears at the top of the visitor page.

## Put it online with GitHub Pages (one time, about 10 minutes)

1. Sign in at github.com (or create a free account).
2. Click **+** at the top right, then **New repository**. Name it something like `wwii-museum`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html`, `admin.html`, and `collection.json` (plus `logo.png` if you have it), then click **Commit changes**.
4. Open **Settings**, then **Pages**. Under "Branch", choose **main** and **/(root)**, then **Save**.
5. After a minute or two, the page shows your site address, such as `https://yourname.github.io/wwii-museum/`.
6. Make a QR code of that address (any free QR generator works) and print it for the entrance and tables.

The camera only works on an `https://` address, which GitHub Pages gives you automatically.

## Add pieces

1. On your phone, open `https://yourname.github.io/wwii-museum/admin.html`. Visitors never see a link to this page.
2. Take 2–4 photos of the piece as it hangs: straight on, a little from the left and right, and in the room's normal light. Fill the frame with the piece. The first photo is the one visitors see.
3. Type in the title, date, story, who donated it, and anything else you have. Tap **Add to collection**.
4. Add as many pieces as you like, then tap **Download collection.json**.
5. In your GitHub repository, click **Add file**, then **Upload files**, drop in the new `collection.json`, and **Commit changes**. The live site updates within a minute or two.

Nothing is saved until you download and upload the file. If you leave the staff page early, it warns you first.

## Fine-tuning recognition

Use **Test recognition** on the staff page while standing where visitors stand. Each piece shows a match score.

- If labels open for the wrong piece, raise the threshold (for example, from 0.70 to 0.75).
- If the right piece is slow to open, lower it a little, or add another photo of that piece.
- Glass-covered frames reflect light. A photo taken at a slight angle usually helps.

After changing the threshold, download and upload `collection.json` again.

## Good to know

- Recognition runs on the visitor's own phone, so nothing they point at is sent anywhere. It needs a data or Wi-Fi connection the first time to load.
- Each piece has its own link, such as `.../#honorable-service-pin-ab12`. You can turn that into a QR code for a specific label.
- Photos are stored inside `collection.json`. A hundred pieces makes a file of roughly 10 MB, which is fine. Visitors on slow data may wait a few seconds the first time.
