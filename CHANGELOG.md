# Changelog

## [1.3.4] - 2026-12-30
- **Installer in Chinese:** the installer window has a language menu now (English and Simplified Chinese). Made by [Coalmeow](https://github.com/Coalmeow), thank you!

## [1.3.3] - 2026-12-29
- **The installer** tells you when your VISE is older than 1.2.1. Version 1.1.0 turned the phone layout files down, 1.2.0 and newer accept them.

## [1.3.2] - 2026-12-28
- **Phones in missions and during calls:** the screen could turn white. All phones in the game share one screen, and it is the game's own again. The Dynamic Island now sits above the picture and no longer covers text. The picture has a slim black border, as before version 1.3.0. If you prefer the picture from edge to edge, copy it from `optional/edge-to-edge-phone` in the zip; phones in missions can then turn white again.
- **App icons, start screens and the frame around the selected app** are square again on that screen.
- **The installer** tells you when your VISE is older than 1.1.0, which can leave far buildings black and signs white, and when your launcher also has a Native version, where VISE cannot load signs, badges and pictures yet.

## [1.3.1] - 2026-12-27
- **The installer** tells you when LARP 0.9 cannot see VISE, and when the launcher is on drive G:, where car badges, signs and shoes cannot load.

## [1.3.0] - 2026-12-26
- **iPhone 18 Pro Full-Glass Screen, Square Ring & Dynamic Island UI Overhaul (Credit: [JustBlan1984](https://github.com/JustBlan1984)):**
  - Updated `prop_am_smartphone_01a.zft` and added `le_screen_b_smartphone_01a.zdr` for rounded screen corners with zero bezel gap and edge-to-edge display scaling.
  - Added **46 stock-verified native `.zmt` layouts**: tighter top status bar (`phone_home_main_onf7cxa.zmt`), rounded-square white selection ring (`phone_app_tile_ysmc48r.zmt`) with top-right notification badges, and **44 app screens** with headers shifted neatly below the Dynamic Island.
  - Updated all **14 wallpapers** to fit the refined top bar, cleaned edges on **36 square app icons**, and added **2 new Cash App bank icons** (`real_apps_vi_cashapp_premium.dgtex` & `_small.dgtex`).

## [1.2.2] - 2026-12-26
- **Synced v3.1.0 Release Alignment:** updated `vise.mod.json` and `Install.bat` to `1.2.2`.

## [1.2.1] - 2026-12-26
- **Edge-to-Edge iPhone 18 Pro Screen Overhaul:** tightened the titanium bezel to 2.0 mm, matched the curved glass corners, and stretched the stored display box full-height behind the Dynamic Island pill (`prop_am_smartphone_01a.zft`).
- **Clean Startup & Upgraded Installer:** removed non-streaming `0x*.zmt` files from `mods/stream/real-iphone/` to eliminate `vise.log` warnings, and added collapsible **Customize parts** toggles to `Install.bat`.

## [1.2.0] - 2026-12-26
- **Native iPhone 18 Pro Home Screen UI Overhaul (VISE v1.0.0):**
  - Added `mods/stream/real-iphone/0xeee9f6b752ffb582.zmt` (`app_tile`): replaces GTA VI's circular app selection ring with a crisp iOS **rounded-square (`UIRectangle`, radius 32)** focus frame, removes the circular drop shadow, and shifts notification badges to the top-right corner of each icon.
  - Added `mods/stream/real-iphone/0xf1a2138fa194fa06.zmt` (`homescreen_main`): tucks the status bar beside the Dynamic Island and tightens the app grid margins and vertical spacing to match an authentic iPhone screen layout.
- **One-folder VISE Manager support:** added schema-valid `vise.mod.json` (`vise.mod.v1`) for VISE v1.0.0 alongside `Install.bat`.

## [1.1.2] - 2026-12-25
- **Maintenance bump:** refreshed installer metadata and checksums to stay in sync with Real Florida Overhaul v2.9.7.

## [1.1.1] - 2026-12-25
- **Maintenance bump:** refreshed installer metadata and checksums to stay in sync with Real Florida Overhaul v2.9.6.

## [1.1.0] - 2026-12-24
- **The iPhone 18 Pro is white.** Body, camera plateau, rings and buttons follow Apple's silver model.
- **The picture fills the screen** instead of leaving a dark strip at the bottom, and the Dynamic Island sits higher.
- **Apple's own iPhone 18 wallpapers** in black, silver, glacier and burgundy, with signal, Wi-Fi and battery symbols next to the island. The symbols are part of the picture and do not change.
- **The installer finds Tequila** as well as VODKA, and the folder it is started from.
- **Not possible yet:** the round frame around the selected app on the phone stays until VISE can replace that part of the menu.

## [1.0.0] - 2026-12-24
First release.

- **The phone is an iPhone 18 Pro in burgundy:** a new model with the camera plateau, three raised lenses, flash, Dynamic Island, Apple logo, buttons and a display that reaches the edges. The game's own phone cases still fit.
- **iPhone box and older iPhones** in the electronics shops, with the Apple logo instead of the bowl of fruit.
- **iPhone 18 wallpapers** in burgundy, glacier, silver and black, and eight Miami ones.
- **Official icons for all 18 apps:** WhatsApp, ChatGPT with its white background, Instagram, Uber, Cash App, Coinbase, Tinder, Zillow, Google Maps, The Weather Channel, Miami Herald, AAA and Apple's own apps, as rounded squares like on a real iPhone.
- **Inside the apps:** real start screens for Tinder, Zillow, Uber, Cash App, Coinbase and AAA, the WhatsApp chat background, a green Cash App from the card to the savings page, and the iPhone's green and red call buttons.
- **Profile pictures** of real brands on Instagram: Nike, 7-Eleven, Popeyes, Arby's, Checkers, Sprite, Budweiser, Corona, Beck's, Cheetos, TMZ, Topgolf, Miami International Airport, Miami Police and Miami Beach Police.

