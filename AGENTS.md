# hollowheart-play

This repository holds only the built game. Never edit `index.html` or `art/` by hand. They are published from the source repository with `npm run publish:play -- --push`.

## Work on `main`

- Commit and push straight to `main`. No session branches, no pull requests.
- This also holds for cloud sessions and worktrees that start on another branch. Push them with `git push origin HEAD:main`.
- Before each push, run `git pull --rebase origin main`. If it conflicts, keep both sides' work. Never force-push.
- Use a branch only when Onur asks for one. If a change looks risky, say so before you start.
- A push to `main` updates the live site. Play the build first.
