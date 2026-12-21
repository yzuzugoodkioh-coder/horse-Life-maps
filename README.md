# Horse Life Community Map

An unofficial, browser-based map viewer for Horse Life. The site is read-only; map images and pins are managed by repository contributors.

## Using the map

1. Open `index.html` in a browser.
2. Select Map 1, Map 2, or Map 3 from the vertically ordered **Maps** list.
3. Choose one of the two layers, **Ground** or **Sky**, listed below the map selector.
4. Drag with a mouse or swipe on a touchscreen to pan. Use the round controls to zoom or reset the view. Search pins or filter them by category as needed.

Map 1's Ground layer displays `assets/map1.png`. Other map and layer images and pin locations have not been added yet.

## Editing access

The site does not provide editing or image-upload controls. Repository access is managed through GitHub under **Settings → Collaborators**. Only people with write access can change the files; pull requests from other users do not appear on the published site unless a repository maintainer accepts them.

The read-only notice is a user-interface indicator. Actual write restrictions are enforced by GitHub repository permissions; a static site cannot prevent users from changing what is displayed in their own browser.

## Map images and pins

Map 1's Ground layer uses the supplied 1200×1000 image. To add or update map images and pin locations, repository maintainers can update files under `assets/` and the `PIN_DATA` array in `index.html`.
