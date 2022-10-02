This mod is in use on the Archlinux Club servers, maintained by h0tc0d3, and contains the following modifications:

- Added voting for game type modifiers.
    ![Archlinux Club Game Mods](https://www.archlinux.club/xonotic/gamemods.jpg)
  - [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/7a64e18d0aab8c4f39d0a8c0648018d5f30d4e07](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/7a64e18d0aab8c4f39d0a8c0648018d5f30d4e07)

    - <img src="https://archlinux.club/xonotic/gamemod/xpm.png" alt="Xonotic PRO Mode" width="64" height="64" /> XPM: Xonotic PRO Mode [https://xonotic.fandom.com/wiki/Mods](https://xonotic.fandom.com/wiki/Mods)
    - <img src="https://archlinux.club/xonotic/gamemod/instagib.png" alt="Instagib" width="64" height="64" /> Instagib: [https://gitlab.com/xonotic/xonotic/-/wikis/InstaGib](https://gitlab.com/xonotic/xonotic/-/wikis/InstaGib)
    - <img src="https://archlinux.club/xonotic/gamemod/nade.png" alt="Nade" width="64" height="64" /> Nades: [https://gitlab.com/xonotic/xonotic/-/wikis/Nades](https://gitlab.com/xonotic/xonotic/-/wikis/Nades)
    - <img src="https://archlinux.club/xonotic/gamemod/nix.png" alt="NIX" width="64" height="64" /> NIX: Random Weapon Mod [https://gitlab.com/xonotic/xonotic/-/wikis/NIX](https://gitlab.com/xonotic/xonotic/-/wikis/NIX)
    - <img src="https://archlinux.club/xonotic/gamemod/skill.png" alt="Skill" width="64" height="64" /> Skill: Reduce hagar and electro power. Which reduces the noskill advantage.
      - [https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1057](https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1057)
      - [https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1056](https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1056)
    - <img src="https://archlinux.club/xonotic/gamemod/powerup.png" alt="Powerup" width="64" height="64" /> Powerups: Powerups in game
    - <img src="https://archlinux.club/xonotic/gamemod/buff.png" alt="Buff" width="64" height="64" /> Buffs: Buffs in game
    - <img src="https://archlinux.club/xonotic/gamemod/hook.png" alt="Grappling Hook" width="64" height="64" /> Hook: Grappling Hook [https://gitlab.com/xonotic/xonotic/-/wikis/Grappling-Hook](https://gitlab.com/xonotic/xonotic/-/wikis/Grappling-Hook)

- Added improved weapon effects. Allows you to better dodge and direct missiles. Enable: cl_particles_pro 1
  - [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/ced2fd9bd6405da91e60041a567679658823f84f](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/ced2fd9bd6405da91e60041a567679658823f84f)

- Bot aim improvements.
  - [https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1063](https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1063)

- Improved voting window for maps and game type. Decrease title font size and raise it higher. The title looked disproportionate and wasted usable space. Solve the problem of incorrectly cropped text.
  - [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/63a4bb794129d4a64f8dc4bbadb6f27bbeae87a9](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/63a4bb794129d4a64f8dc4bbadb6f27bbeae87a9)

- Improved scoreboard. The game type font is too big and looks disproportionate. Most of the information did not fit on the screen. Brings the scoreboard to a more familiar look like in other games.
  - [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/257a864fe0fc249ada7be139c8a9754a474c3136](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/257a864fe0fc249ada7be139c8a9754a474c3136)

- Additional patches:
  - [https://gitlab.com/xonotic/xonotic-data.pk3dir/-/commit/81c807a647d49a50684ab4cc898f27f0ef27fb21](https://gitlab.com/xonotic/xonotic-data.pk3dir/-/commit/81c807a647d49a50684ab4cc898f27f0ef27fb21)
  - [https://gitlab.com/xonotic/xonotic-data.pk3dir/-/commit/dc43859d302ddbe54ad41ac6fe518e08f034d689](https://gitlab.com/xonotic/xonotic-data.pk3dir/-/commit/dc43859d302ddbe54ad41ac6fe518e08f034d689)
  - [https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1044](https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1044)
  - [https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1070](https://gitlab.com/xonotic/xonotic-data.pk3dir/-/merge_requests/1070)

Complete source code (except possibly for server-only changes that do not affect csprogs.dat or other code sent to clients) to be found on [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commits/archlinuxclub/](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commits/archlinuxclub/)

Build command:

`make qc QCCFLAGS_WATERMARK=xonotic-v0.8.5_r2-votpidor-edition`

Icons used:
- <https://www.flaticon.com/authors/amethystdesign>
- <https://www.flaticon.com/authors/justicon>
- <https://www.flaticon.com/authors/febrian-hidayat>
- <https://www.flaticon.com/authors/smalllikeart>
- <https://www.flaticon.com/authors/those-icons>
- <https://www.freepik.com/>
- <https://flat-icons.com/>
