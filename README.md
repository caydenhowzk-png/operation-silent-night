# Operation Silent Night

A Christmas Eve codebreaking mystery in six stages. Static HTML, CSS and JavaScript: no server, build step, accounts or API keys.

Allow 45-75 minutes. Pen and paper recommended. Progress is saved in your browser.

## Files

    index.html            page to open
    style.css             appearance and animations
    script.js             game logic and puzzle data
    assets/images/        browser tab icon (other visuals are drawn by CSS and JavaScript)
    assets/sounds/        note only (the Morse audio is generated live)
    .nojekyll             tells GitHub Pages to serve the files as they are

Upload everything to the top level of your repository, so that index.html is not inside another folder.

## Publish with GitHub Pages

1. Sign in at github.com and choose **New repository**. Name it `operation-silent-night`. Choose **Public** (required for Pages on the free plan).
2. Unzip the download. In the new repository choose **uploading an existing file** (or **Add file > Upload files**).
3. Open the `operation-silent-night` folder, select everything inside it and drag it in. Commit the changes.
4. Go to **Settings > Pages**. Under **Build and deployment** choose **Deploy from a branch**, then branch `main`, folder `/ (root)`, and **Save**.
5. Wait a few minutes. The address appears on that page: `https://YOUR-USERNAME.github.io/operation-silent-night/`

`.nojekyll` is hidden on some computers. The game works without it.

## Test the live site

- Open the address in a private window, on both a phone and a computer.
- Press **Begin investigation**, accept, and check that the first stage appears.
- Enter a wrong answer (you should be refused), then request a hint.
- Solve stage 1, refresh, and check you are still on stage 2.
- On stage 2, press **Play transmission** (turn the volume up).
- Press **Restart investigation**, then **Erase and restart**.

If you see a 404, check that index.html is at the top level and give Pages a few more minutes. If the page is unstyled, style.css did not upload.

## Reset

Use **Restart investigation** at the bottom of the game. Progress is stored separately on each browser and device.

## About answer security

This is a casual puzzle game, not a secure system. Everything runs in the visitor's browser. Later stages are scrambled so they do not appear as readable text in the source, but the scrambling is weak: someone who reads script.js can study it, solve the ciphers with tools or brute-force the locks. Do not treat any answer as secret.
