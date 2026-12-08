# Wii Borderless Setup

A Windows-side workaround for windowed Wii PC builds that lack a fullscreen option. This is a setup guide, not a Wii homebrew app, a game build, or a custom fork of Borderless Gaming.

## Downloads and source

- [Official Windows download from the developer](https://legacy.borderlessgam.ing/)
- [Official Borderless Gaming 9.6.0 release and source archives](https://github.com/andrewmd5/Borderless-Gaming/releases/tag/9.6.0)
- [Browse the exact upstream source revision](https://github.com/andrewmd5/Borderless-Gaming/tree/d6a541a64a2a9baf0f4aae55434a21fd9c93b8aa)

## Use with a Wii PC build

1. Launch the PC build in a normal window.
2. Open Borderless Gaming and identify the running game window in the applications list.
3. Select the game window and move it to **Favorites** using the right arrow. This should apply borderless windowed mode.
4. If the window does not appear in the list, check that it is visible and that both programs are running at the same privilege level. Prefer normal user permissions where possible. If the display or crop looks wrong, remove the game from Favorites and use its normal window mode.

This changes the window border and sizing, not the game's rendering resolution, performance, or support for exclusive fullscreen. Compatibility depends on the PC build. No game files are included.

## Credit

Borderless Gaming is developed by Andrew and upstream contributors. Its source is distributed under the upstream GNU GPL v2. The links above point to the upstream release and code rather than presenting the software as an original project.
