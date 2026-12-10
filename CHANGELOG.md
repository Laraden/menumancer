# Changelog

**English** · [Русский](CHANGELOG.ru.md)

Full notes for every version: [Releases](https://github.com/Laraden/menumancer/releases).

<!-- Add each new version here and in CHANGELOG.ru.md. -->

## 1.5.2

Fix for Dota's update of December 10 (Dark Carnival, act 2 part 2): your video background works on the event screen again. Update the
app and keep Dota closed: your background reinstalls itself. “Read comic” sits next to “Open website” right under “View Event”.

## 1.5.1

Fix for Dota's update of December 8 (Dark Carnival, act 2): with a Menumancer background Dota stopped at start with “Unable to find
child 'DarkCarnivalDashboard2'”. Update the app and keep Dota closed: your background reinstalls itself. If Valve changes the event
menu again, the app keeps Valve's event background instead of breaking Dota. “Open website” sits under “View Event”, and important
updates open the update window by themselves.

## 1.5.0

The video background is back in the main menu after Dota's Dark Carnival update. “Treasure button” is now “Event button”: Valve’s
“View Event” button in the center, on the right or off. Report a problem builds an archive for Telegram or Discord, and FFmpeg is
found after “Download” and “Browse” without a restart.

## 1.4.1

Updates write the new version into the same file, so the app's desktop icon stays in place (from the next update on). The
“Pre-release versions” switch is gone: every update reaches everyone. Ready video looks no longer smear the picture (less blur
and grain), importing your own ZIP keeps one installed background, and recipes from Wallpaper Engine scenes can be imported.

## 1.4.0

A new, calmer interface across the whole app: sections in two groups, calm colours, a page glow in the colours of the background in
Dota, and the same words everywhere. The Library has an “In Dota now” card that changes what the menu shows and the treasure button with
one rebuild, Create has source tiles and “Build right away”, video gets a Look tab, Cinema is back in “What the menu shows” with buttons
for friends and events, playlists can rebuild their backgrounds, Settings holds the update-check switch and “Back to clean Dota”, and the first
start checks Dota and FFmpeg. The voice folder is found correctly when Dota has its own voice language. License agreement 1.2.

## 1.3.2

Fixes for backgrounds that came out black or didn't show. English voice works without `-lv` (the app sets Dota's voice to a folder
with no voice files; heroes still speak English), the background is installed again by itself after a Dota patch, About has
“Report a problem”, the Cinema menu look is removed (it hid Dota Plus stats in matches), Intel graphics encodes are checked for black
output, Dota moved to another drive is found correctly, and Wallpaper Engine scenes look closer to the original.

## 1.3.1

Fixes and safety. The app asks for your language on the first start and shows release notes in it, and the video guide is linked in
the app. Menu customization stays strictly in the menu (Dota Plus, hero pages and matches untouched; “Own hero cards” removed), only
mods built by the app go into Dota, the treasure button is on by default, updates are checked at every start, and many bugs in Apply,
language switching, Create, music and sharing are fixed.

## 1.3.0

Wallpaper Engine scenes come over more faithfully: their own shaders and Workshop effects, scripts, the property choices you made in WE,
video inside a scene, reflections, particles and puppets closer to the original, and four WE demo scenes are available again. 3D scenes
say plainly that they aren't supported yet.

## 1.2.0

Big update: the Scenes section (beta) with the app's own engine. App templates, your own picture with depth and Wallpaper Engine scenes
become menu backgrounds, with a layer and effect editor and a cinema-style frame. A scene's video is checked and tuned to fit 19.2 MB,
and rendering is faster. Loop search by motion, 30 fps by default.

## 1.1.2

The background now shows in the game with English and other voice languages: the `dota_lv` folder and the `-lv` launch option, and a
question about the voice language before the first install.

## 1.1.1

A new version of the license agreement (1.1): the app shows it at the first start after the update.

## 1.1.0

Big update: Dota menu customization (beta), hero figures, a menu look of its own for every background, music on the background card
(beta), section guides, Czech language. “Recipes” are now called presets.

## 1.0.0

The first public version.
