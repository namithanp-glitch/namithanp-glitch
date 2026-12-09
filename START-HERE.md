# NAMITHA NP — FUTURISTIC GAME-STYLE GITHUB PROFILE
## Start here

This package is for the public GitHub profile repository named exactly `namithanp-glitch`.

### Important platform note
A GitHub profile README is not a full interactive website: GitHub does not run custom JavaScript or CSS in README content. This package uses an animated SVG hero and GitHub Actions-generated contribution snake, plus a game-inspired HUD layout. For a fully interactive 3D world with mouse movement, 3D models, sound, and game-like navigation, create a separate website and link it from this profile.

## Step 1 — Keep the old ZIP aside
Use this new package instead. Do not mix the old ZIP's files with this package.

## Step 2 — Create or open the profile repository
1. Sign in at https://github.com.
2. Open https://github.com/new if you do not already have the special profile repository.
3. Repository name must be exactly `namithanp-glitch` (same as your username).
4. Set it to Public.
5. If it already exists, open it and use it. Do not create a duplicate.

## Step 3 — Clone with GitHub Desktop
1. Open GitHub Desktop and sign in.
2. Choose File → Clone repository.
3. Select `namithanp-glitch/namithanp-glitch`.
4. Click Clone, then Show in Explorer.

## Step 4 — Copy this package
1. Extract `Namitha_GitHub_Profile_Futuristic_Game_Style.zip`.
2. Open the extracted `namitha-github-profile-v2` folder.
3. Copy its contents into the cloned repository folder.
4. If Windows asks to merge folders, choose Yes.
5. Confirm this structure exists:

```text
namithanp-glitch/
├── README.md
├── assets/
│   ├── hero.svg
│   └── profile-photo.jpg
└── .github/
    └── workflows/
        └── snake.yml
```

## Step 5 — Commit and push
1. Open the cloned repository in VS Code if you want to inspect the files.
2. Return to GitHub Desktop.
3. Summary: `Build futuristic game-style profile`.
4. Click Commit to main.
5. Click Push origin.

## Step 6 — Run the snake workflow
1. Open the repository on GitHub.
2. Click Actions.
3. Enable workflows if prompted.
4. Select `Generate contribution snake`.
5. Click Run workflow → Run workflow.
6. Wait for a green check mark.
7. Confirm an `output` branch was created.

The snake image in the README uses that output branch. It may not show until the workflow succeeds.

## Step 7 — View your profile
Open https://github.com/namithanp-glitch.

## Troubleshooting
- Hero not showing: check `assets/hero.svg` is in the repository and the filename is exact.
- Snake missing: check Actions for a failed run and read the error; run it again after fixing.
- README not showing: repository must be Public, named exactly as your GitHub username, and README.md must be at the root.
- Stats images are provided by third-party services and can sometimes be temporarily unavailable.

## Design details
- Dark futuristic interface with cyan, violet and magenta neon accents.
- Your uploaded photo is embedded in the hero SVG and also included separately.
- Student profile: B.E. CSE — AI & ML; interested in Web Development.
