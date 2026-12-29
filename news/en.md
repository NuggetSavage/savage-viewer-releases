<!--
News of the Savage Viewer login screen.

The viewer reads this file at every start from the public downloads
repository (NuggetSavage/savage-viewer-releases, branch main, news/en.md):
a change there shows for everybody at the next launch, with no new version.
The copy in the private source repository is compiled into the viewer and
shows until the first download.

One news item = one "##" heading, newest first. Under it a changelog, in this
order, leaving out an empty section:

## 2026-10-08 — Savage 0.0.0

New

- Feature name (Beta): one short fact. Where to find it.

- Another feature: one short fact.

Fixed

- What was wrong, in a few words

[Release page](https://example.org/optional-link)

- "New", "Changed" and "Fixed" stand alone on their line, WITHOUT "###", and
  an empty line stands between all lines. Viewers 0.12.1 to 0.15.0 read this
  same file: they drop "###" lines and join lines that have no empty line
  between them. No ** either: they show the stars. From 0.16.0 the viewer
  draws the sub-headings, the bullets and the name before the colon itself.
- Written like a changelog, not like a conversation: no "you", no "your".
- Date YYYY-MM-DD, then "—". Title under 120 characters, text under 600.
- One https:// link per item, optional. At most 20 items show.
- One file for every language: Savage has no fr.md or ja.md.
-->

# Savage Viewer news

## 2026-12-28 — Savage 0.17.0

New

- Top-down view (Beta): camera from above, roof hidden, click to walk. World menu.

- Search everything (Beta): one box for items, friends, places and settings. Ctrl+Shift+P.

- Raised snow (Beta): snow about 3 cm thick. Savage Weather window.

Changed

- Logo: two crescents joined by a star

- Snow on avatars (Beta): clumps and loose flakes

Fixed

- Hair motion (Beta): buns and more kinds of hair move, and Drag to pull works

- Clothing motion (Beta): Add item works

[Release page](https://github.com/NuggetSavage/savage-viewer-releases/releases/tag/v0.17.0)

## 2026-12-27 — Savage 0.16.0

New

- Hair motion (Beta): does not work with most hair yet. Me menu.

- Jewelry swing (Beta): earrings and necklaces sway. Me menu.

- Sparkle (Beta): shiny jewelry glints. Preferences > Graphics.

- Outfit compare (Beta): several looks in a row. Me menu.

- Shape blend (Beta): mix two shapes. Shape editor.

- Auto camera (Beta). Preferences > Camera.

- Packing preview (Beta). Preferences > Build.

- Filing rules (Beta). Contents menu.

- New login page (Beta): switch at top right.

Changed

- Snow on avatars: a raised layer

Fixed

- Snow on avatars under trees

- Camera page: Apply and Discard

[Release page](https://github.com/NuggetSavage/savage-viewer-releases/releases/tag/v0.16.0)

## 2026-12-24 — Savage 0.13.0

New

- Import window: textures, sounds, meshes and animations in one place. Build > Import.

- Appearance editors: Reset button.

- World map: scale bar and smoother movement.

- Sectors and Region borders (Beta): two map layers. World map legend.

- Fade objects in and out (Beta): at the draw distance. Preferences > Graphics.

Fixed

- Resizing a copied object no longer changes the original

- Photos no longer save as black

- Reflections no longer sparkle on polished surfaces

- Far avatars stay whole while the camera moves

[Release page](https://github.com/NuggetSavage/savage-viewer-releases/releases/tag/v0.13.0)

## 2026-12-23 — Savage 0.12.1: snow on avatars and Director scene files
Snow on avatars is softer and has depth, and the Weather window has an Amount slider for it (0% turns it off). It no longer lands inside hoods, collars or sleeves, and on the upper body it settles only on the outer layer (the hood, not the hair under it). Director scene files keep more of the scene: a check before saving lists what can't go in the file, a report after loading lists what came in, and new Beta options let you teleport to the scene's region and choose who "my avatar" means. Scene files saved in 0.12.1 need 0.12.1 or later to open.
[Release page](https://github.com/NuggetSavage/savage-viewer-releases/releases/tag/v0.12.1)

## 2026-12-08 — Savage 0.12.0: weather, snow and 90 updates
Rain and snow can now be coloured, with ready-made presets (Blood rain, Ash, Acid rain, Dust storm, Autumn) and your own saved presets in the Weather window. Wind can blow leaves, paper and tumbleweeds. Snow on the ground gets deeper, with fresh powder, drifts and footprints, and costs about half as much to draw. Snow on avatars has a new look: it stays where the body faced the sky and slides off when it turns away. All weather extras are off until you turn them on.
[Release page](https://github.com/NuggetSavage/savage-viewer-releases/releases/tag/v0.12.0)

## 2026-12-08 — Savage 0.12.0: graphics and interface
New Beta options in Preferences > Graphics: Smooth detail changes blends objects between detail levels instead of popping, and Far terrain shows land past your draw distance. Dynamic ground sit puts ground sits on the ground. Vehicles get instruments for boating, flying and driving. Textures decode faster and see-through objects cost less. The login screen has a new layout, with the version and Update button at the bottom right. "Tear-off windows" is now "Drag a window outside the viewer's window", and your choice carries over.

## 2026-12-08 — Savage 0.12.0: fixes
A saved Director track now keeps its own look, and loading another track no longer keeps the last one's look. In a scene file, "Put back what I had" also puts back having no track. Camera smoothing at 0 stops the zoom glide, static eyes stay still after Stop animations, and ray-traced shadows and lights no longer flicker. About 25 smaller fixes in chat, inventory, building and the Pay window.

## 2026-12-07 — Savage 0.11.0: scene files and GShade renders
Save scene keeps your Director track, camera, sky, water, time of day, Savage weather and graphics settings in one .savagescene file, and Load scene lets you pick which parts to load. It is in World > Environment and the Director's Library tab. Director renders can now include GShade and ReShade effects (Output tab, Windows, Beta). Customize interface gets Undo, Redo, Discard and Apply buttons. Snow on avatars was reworked and is off by default.
[Release page](https://github.com/NuggetSavage/savage-viewer-releases/releases/tag/v0.11.0)
