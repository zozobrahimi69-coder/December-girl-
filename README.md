# December Girl

A birthday website built with React and Vite: Opening, Her Universe, Letter and Secret pages.

## Add your pictures
Copy them into `src/assets/gallery/`:
- `exo.jpg`, `aespa.jpg`, `taeyong.jpg` replace the three artworks.
- Any other image appears under "More of her little obsessions".

Text is edited in `src/content.js`.

## Run locally
Requires Node.js 20.19+ or 22.12+.

    npm install
    npm run dev

## Upload to GitHub
1. Create a new repository at github.com/new.
2. Choose "uploading an existing file", drag in the **contents** of this folder, and commit.
   Or with git:

       git init
       git add .
       git commit -m "December Girl"
       git branch -M main
       git remote add origin https://github.com/USERNAME/december-girl.git
       git push -u origin main

## Deploy on Vercel
1. At vercel.com/new, import the repository.
2. Framework preset: Vite. Build command `npm run build`, output `dist`.
3. Press Deploy and send her the link.

Note: the deployed site is public to anyone with the link. A public GitHub repository also shows the letter and pictures; choose "Private" to keep the code hidden.
