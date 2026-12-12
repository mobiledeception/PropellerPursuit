# Propeller Pursuit

3D drone capture the flag that runs in the browser. Steal an enemy flag, fly it back to your team's pad, and bump flag carriers to knock their flag loose. It has five arenas (Neon Arena, Army Course, Office Floor, Open Field and Coral Reef), 2 to 4 teams, and four difficulty levels.

It works on computers (keyboard) and on phones and tablets (touch controls).

## Put it online with GitHub Pages

1. Create a new repository on GitHub, for example `propeller-pursuit`. It can be public, or private if your plan includes Pages for private repositories.
2. Upload everything in this folder to the top level of the repository: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` and the `icons` folder. On github.com, use **Add file → Upload files** and drag the files and the `icons` folder in. (`.nojekyll` is hidden on some computers. It's an empty file and the game works without it.)
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, then click **Save**.
4. After a minute or two the page shows your link, like `https://YOUR-NAME.github.io/propeller-pursuit/`. Share that link.

Pages serves over https, which the full screen, install and offline features need.

### Updating the game

Replace `index.html` with the new version. Then open `sw.js` and change `const VERSION = 'pp-v1';` to `pp-v2` (then `pp-v3`, and so on). That tells phones that installed the game to pick up the new version.

## Playing on a phone

- Turn the phone sideways. The game asks you to if you start in portrait.
- **Left thumb:** touch anywhere on the left side and drag. Up flies forward, down flies back, left and right turn.
- **▲ / ▼:** hold to climb or descend.
- **DASH:** a quick burst toward the direction you're holding. The red fill shows when it's ready again.
- **II** pauses, **CAM** switches the camera, and **⛶** goes full screen.

### Full screen on Android (Chrome, Samsung Internet, Firefox)

Tap **Play full screen** under the Start button, or **⛶** during a match. To get an app icon that always opens full screen, open the Chrome menu (⋮) and tap **Add to Home screen** or **Install app**.

### Full screen on iPhone

iPhone Safari doesn't let web pages go full screen, so add the game to your Home Screen instead. It then opens full screen like an app:

1. Open the game link in Safari and tap the **Share** button. On iOS 26, tap **•••** at the end of the address bar first, then **Share**.
2. Scroll down and tap **Add to Home Screen**.
3. Leave **Open as Web App** turned on (iOS 26), then tap **Add**.
4. Open **Propeller Pursuit** from your Home Screen and turn the phone sideways.

The game shows these same steps if you tap **Play full screen** on an iPhone. On iPad, the full screen button works in Safari directly.

After the first visit the game also works offline.

## Keyboard controls (computer)

W/S forward and back, A/D turn, ↑/↓ up and down, E dash, C camera, Space or Esc pause, M sound. You can change keys under **Customize controls** in the menu.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game: graphics, sound and logic in one file. It loads three.js r128 from cdnjs. |
| `manifest.webmanifest` | Lets phones install the game with an icon and open it full screen in landscape. |
| `sw.js` | Offline cache so the game opens without a connection after the first visit. |
| `icons/` | App icons for the Home Screen and the browser tab. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

You can also open `index.html` straight from your computer to play. The install and offline features only work once it's online.
