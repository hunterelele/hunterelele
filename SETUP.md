# Going live

Nothing here is on GitHub yet. These are the steps once Hunter approves.

1. **Create the profile repo.** New public repository named exactly `hunterelele` under the hunterelele account. GitHub shows its README.md on the profile.
2. **Push these files** to the default branch (`main`): `README.md`, `assets/`, `.github/workflows/`, `profile-3d-settings.json`.
3. **Run both workflows once.** Actions tab, open "Refresh profile cards", press Run workflow. Do the same for "Contribution snake". Until they run, the stats, streak, snake and 3D images show as broken.
4. **Count private work.** Settings, Public profile, Contributions and activity, tick "Include private contributions on my profile". Most of the repos are private, so this matters.
5. **Polish.** Pin six repos (suggested: fluxer-discord-migration, free-for-students, eleleDNS, free-for-devs, themes, plus FluxerList-Bot if it goes public) and set a short status.

## Optional upgrades

- **Private stats on the cards:** create a personal access token with `repo` and `read:user`, save it as the repo secret `PROFILE_TOKEN`, and swap `secrets.GITHUB_TOKEN` for `secrets.PROFILE_TOKEN` in `profile-cards.yml`.
- **Arcade instead of snake:** replace `snake.yml` with `abozanona/pacman-contribution-graph@main` (games: pacman, breakout, galaga, puzzle-bobble, bomberman, minesweeper).
- **Editing the art:** every SVG in `assets/` is plain text. Change words directly, keep the colors: cocoa `#160F0E`, blush `#F7D8CF`, nude `#E9B5A6`, rose `#D4897B`, mauve `#B76E79`, deep `#7C3D4B`, gold `#E7C79C`.
