# Contributing to the Developer Wall

## 1. Fork and clone

Sign in to GitHub and select **Fork** on the original repository. Open your fork, select **Code**, and copy its HTTPS URL. In the terminal, replace `YOUR_FORK_URL` with the URL you copied and run:

```sh
git clone YOUR_FORK_URL developer-wall
cd developer-wall
```

## 2. Create your branch and profile

Replace `GITHUB_USERNAME` with your GitHub username in the branch name, filename, and commands below.

```sh
git switch -c contributor/GITHUB_USERNAME
```

Create `contributors/GITHUB_USERNAME.md` in your editor. Use the [example profile](contributors/example.md) as a guide and include:

- Your name as the top-level heading.
- Your GitHub username with the `@` prefix.
- Your interests.
- Your favorite programming language. If you have yet to choose one, write `Still exploring`.
- A `What I learned` section with a short description of what you learned in the workshop.

Add only your own profile file to the pull request.

## 3. Commit and push

```sh
git add contributors/GITHUB_USERNAME.md
git commit -m "Add GITHUB_USERNAME to the Developer Wall"
git push -u origin contributor/GITHUB_USERNAME
```

## 4. Open a pull request

On GitHub, open your fork and select **Compare & pull request**. Set the base to the original repository’s `main` branch and the compare branch to `contributor/GITHUB_USERNAME` on your fork. Use a descriptive title such as `Add GITHUB_USERNAME to the Developer Wall`.

Check the **Files changed** tab to confirm that your profile is the only change. If a reviewer requests edits, update your profile on the same branch, commit the changes, and push again. GitHub updates the existing pull request automatically.

## Certificate checklist

- Your branch is named `contributor/GITHUB_USERNAME`.
- Your only change is the new `contributors/GITHUB_USERNAME.md` file.
- Your profile includes all the required information.
- Your commit message describes the contribution.
- Your pull request targets `main` in the original repository.
- Your submission passes the required validation and is approved and merged.
