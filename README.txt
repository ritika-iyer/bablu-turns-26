BABLU 26 — Birthday website

FILES
- index.html: the complete website. No build step or dependencies required.
- photos/: optional folder for your own photo copies (the current page also lets you preview photos locally).

PREVIEW
Double-click index.html to open it in a browser.

ADD YOUR PHOTOS
Open the page and use the photo picker in the scrapbook section. This previews photos in your browser only.
For photos to appear for Bablu when he opens the hosted site, embed them in the website instead:
1. Create a folder named photos beside index.html.
2. Put your chosen images in it (e.g. memory-1.jpg).
3. In index.html, replace each photo-slot placeholder with:
   <img src="photos/memory-1.jpg" alt="A favourite memory">
4. Keep image files inside the photos folder.

PERSONALISE
- Edit the birthday letter directly in index.html.
- Replace [WRITE YOUR SURPRISE HERE] with the actual surprise (gift, plan, clue, etc.).
- Change the sample captions to your inside jokes.

FREE NETLIFY HOSTING
1. Visit https://app.netlify.com/drop
2. Sign in or create a free account if prompted.
3. Drag the entire bablu26_birthday_site folder (or its ZIP contents) onto the page.
4. Netlify will publish it and provide a public URL ending in netlify.app.
5. In Site settings, you can change the site name if an available name suits you.

Important: the photo picker is a local preview tool, not a photo uploader. Embed the photos in the folder before publishing so they are visible to visitors.
