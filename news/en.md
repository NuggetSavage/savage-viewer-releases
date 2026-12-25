<!--
News of the Savage Viewer login screen.

The viewer reads this file at every start from the public downloads
repository (NuggetSavage/savage-viewer-releases, branch main, news/en.md):
a change there shows for everybody at the next launch, with no new version.
The copy in the private source repository is compiled into the viewer and
shows until the first download.

One news item = one "##" heading, newest first:

## 2026-10-08 — Title of the news item
Plain text (no bold, no list, no image). An empty line starts a paragraph.
[Read more](https://example.org/optional-link)

- Date YYYY-MM-DD, then "—". Title under 120 characters, text under 600.
- One https:// link per item, optional. At most 20 items show.
- One file for every language: Savage has no fr.md or ja.md.
-->

# Savage Viewer news

## 2026-12-24 — Savage 0.13.0: one Import window and a smoother map
Upload meshes, sounds, textures and animations from one Import window, and see the price before you pay. The Appearance editors have a Reset button. The World map moves more smoothly. Fixed: resizing a copied object no longer changes the original, and some photos no longer save as black. New Beta options stay off until you turn them on.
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
