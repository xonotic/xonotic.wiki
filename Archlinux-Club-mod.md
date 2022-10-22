This mod is in use on the Freesh Meat servers, maintained by h0tc0d3, and contains the following modifications:

- Added voting for game type modifiers.
    ![Freesh Meat Club Game Mods](https://www.archlinux.club/xonotic/gamemods.jpg)
  - [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/72b48e0ce4c838a9558da831ef3116819287d981](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/72b48e0ce4c838a9558da831ef3116819287d981)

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

- Added random movement and dodging for the bot. Which makes the game more like playing with a human. The bot also moves more left-right than back and forth to make it more like a strafe. [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/e1aa2724bfc7a91a2357f2c36caa15c2e7b000fb](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/e1aa2724bfc7a91a2357f2c36caa15c2e7b000fb)

- Added improved weapon effects. Allows you to better dodge and direct missiles. Enable: cl_particles_pro 1
  - [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/6c3e696505d64502dbd508f431890930226b78ae](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/6c3e696505d64502dbd508f431890930226b78ae)

- Improved voting window for maps and game type. Decrease title font size and raise it higher. The title looked disproportionate and wasted usable space. Solve the problem of incorrectly cropped text.
  - [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/7f9e745e31e8765ff86a8ba86ad8e8be464e0a4d](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/7f9e745e31e8765ff86a8ba86ad8e8be464e0a4d)

- Improved scoreboard. The game type font is too big and looks disproportionate. Most of the information did not fit on the screen. Brings the scoreboard to a more familiar look like in other games.
  - [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/0f3d0ae16e0d91ba1418f07082071139b88ad22a](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commit/0f3d0ae16e0d91ba1418f07082071139b88ad22a)


Complete source code (except possibly for server-only changes that do not affect csprogs.dat or other code sent to clients) to be found on [https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commits/archlinuxclub/](https://gitlab.com/h0tc0d3/xonotic-data.pk3dir/-/commits/archlinuxclub/)

Build command:

`make qc QCCFLAGS_WATERMARK=xonotic-v0.8.5_r5-votpidor-edition`

Icons used:
- <https://www.flaticon.com/authors/amethystdesign>
- <https://www.flaticon.com/authors/justicon>
- <https://www.flaticon.com/authors/febrian-hidayat>
- <https://www.flaticon.com/authors/smalllikeart>
- <https://www.flaticon.com/authors/those-icons>
- <https://www.freepik.com/>
- <https://flat-icons.com/>
