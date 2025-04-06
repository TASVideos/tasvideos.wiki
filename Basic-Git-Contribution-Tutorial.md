Git can be confusing sometimes, so this page explains a way of contributing your changes and shouldn't run into the usual git troubles.

**TL;DR**: Fork the repo. And then always: Sync `main`, create new branch, commit changes on new branch, PR new branch. (In particular, never commit on `main`)

# Initial steps (only once)
## Forking the repository
Fork the repository by clicking the "Fork" button.

The default settings for the fork are fine.
> ![01fork](https://github.com/TASVideos/tasvideos/assets/22375320/cda77ab3-8ab3-41b5-92d5-f01d927715a1)

# Contribution cycle
Always repeat these steps for a new change. Never work on your old branches after they have been merged in the main repository.
## 1. Sync your main branch
- Switch to `main` branch
- Click "Sync fork"
- Click "Update branch"

If you're already up to date, you can skip this step.
> ![02syncmain](https://github.com/TASVideos/tasvideos/assets/22375320/a5ba85d8-6082-4bc0-818b-3f50ad0dcc6a)

## 2. Create a new branch based on the main branch
- Switch to `main` branch
- Click `main` in the branch selection
- Enter a new branch name (e.g. `fix-frontpage-bug` or `update-readme` or similar)
- Create this new branch
> ![03newbranch](https://github.com/TASVideos/tasvideos/assets/22375320/f69edcf4-4a85-4c62-9841-d9250fbe89a6)

## 3. Do your changes on that new branch
Now it's time to change files around and thus improve the site!

If you want a local website setup, you now want to check out the [Local Development Setup](https://github.com/TASVideos/tasvideos/wiki/Local-Development-Setup).

You want to **commit** your changes to the branch.

## 4. Pull Request (PR) your changes
- Make sure you're on your new branch
- Click "Contribute"
- Click "Open pull request"
- And then you can enter a title, a description, and submit your pull request.

> ![04pullrequest](https://github.com/TASVideos/tasvideos/assets/22375320/bffbd3d6-f7c0-47f9-a693-3f5a74215be5)
