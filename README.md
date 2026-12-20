# champions-art

Art for a private Roll20 character sheet: locations and figures. The sheet's CSS loads these files by address.

Addresses always name a tag, never a branch, so a released sheet's art can't change under it:

    https://raw.githubusercontent.com/robopuffin/champions-art/<tag>/locations/city.jpg

- `art-6`: fourteen locations and thirty-three figures. `BRIEF.md` says how the locations were made.
- `art-7`: adds Howler's three colour masks and thirteen objects for the sheet's widgets, each with three.
- `art-10`: adds Ogre and Pulsar, the colour kit's two drawings as painted, cut head to sole at 320 px. From here a look is a finished picture, coloured before it is published; a character may have a few variants, each its own file.
- `art-12`: newer paintings of Foxbat, Doctor Destroyer and Esper; first drawings of Black Harlequin and Gauntlet; twenty-eight villains from the books; six variants (`foxbat-aims`, `dr-destroyer-comic`, `black-mamba-scaled`…); six silhouettes for someone unseen or unknown; and `tokens/`, a round token of each figure's face for the map, 280 px.
- `art-13`: `plasmoid` is now the twin-core painting (the 4e look), the earlier one kept as `plasmoid-prismatic`; Armadillo (his 4e look); `bound-sun` and `prominence`, the two sun paintings, a designed character's two forms (its name the user's to confirm); Howler's colour masks removed (nothing recolours since `art-10`).
- `art-14`: Holocaust and Rakshasa; every token remade to the token standard below, and two from the user's own tokens (Blowtorch, Scorpia) for characters with no painting yet.
- `art-15`: Plasmoid re-cut to its opaque body (its plasma's faint edges had left its first and last rows empty, so it measured short of head to sole).
- `art-16`: every location repainted over a layout of its own, each with up to ten things in it that figures stand behind, and a new one, `zug-island`: 1448 × 1086 progressive JPEGs (4:3) at the sheet's indoor or outdoor camera.
- `art-17`: `launchers/`, what fires an attack round's warhead on the sheet (a pistol, a rifle, a bow, a sword's hilt, a knife's handle, a cane, a hand tossing a small thing, a suit's arm, a grabbing hand, a boot, a wrapped fist, a head sending waves, a fist, an open palm): each 128 × 68 px (drawn at 64 × 34), transparent, the warhead's back 44 px in; `<id>.webp` lies under the warhead and `<id>-front.webp` (fingers, a muzzle's lip, a guard) over its back end. The SVG each was drawn from stands beside it.
- `art-18`: `launchers/` painted (inked, with a 1 px warm ivory edge), twenty-nine in place of `art-17`'s fourteen drawn ones. They are the fourteen again, plus eleven that touch the warhead (an eye, a mouth, a finger, a claw, a bite, a kick, a charging shoulder, a throwing hand, a chest's light, a staff, a tentacle) and four that float 2 px clear of it (a magic seal, an aura, a rift, a cosmic body). Same size and layers; the four floating ones have no front.
- `art-19`: `marks/`, what the sheet and the map both show on a figure: the crosshair of an aim (512 px), and STUNNED and KNOCKED OUT in comic lettering (512 × 200). The map's copies are the same files, uploaded to the game owner's Roll20 library.
- `art-20`: `controls/`, a small painting for each control on the sheet that is no attack (an eye, a mask, a thought cloud, a speech balloon, a star, a heart, a power cell, an arm, the clock's rim, four efforts, a scope, nine ways of moving, six movement skills, a wrench, a bag, a case): thirty-two, each 64 × 64 px with 4 px clear all round, drawn at 16 to 26 px; the clock's rim 128 × 128, its middle clear. And `launchers/` again: ten redrawn (the passing boot toe-down, the head, the wrist, the knife, the eyes, the mouth, the charge, the throw, the staff, and `remote` now a hovering drone) and nine more (a ring, an amulet, a wand, a shoulder lamp, a tail, wings, a hand-held device, a portal, a companion), same size and layers; the amulet, the wings and the portal float clear of the warhead and have no front.
- `art-21`: `controls/`, ten of the thirty-two painted again as bolder pictograms, to read at 16 and 20 px and as a plain grey shape: Leaping (a figure at full stretch over an arc), Sneaking (low and wide), Swinging (a figure hanging from a line), Climbing (a figure on a wall), Acrobatics (an X), Contortionist (a knot on a rope), and the efforts Haymaker (a swing arc), Push (a fist in a burst), Brace (planted legs) and Set (four brackets round a dot). Same size and margins.
- `art-22`: `mechanon` is now the chrome painting with the red visor, seen from slightly above like the scenes' camera (the earlier one, gold-lined, stays at `art-12` to `art-21`); his token remade from it.

## Tokens

The user's standard (2026-11-27, the Side ring), for every map token here:

- **Size and shape:** 280 px square, WebP, a full disc, transparent outside it. No text: Roll20 draws the name.
- **Crop:** head and shoulders, the square 2.4 head-heights wide, the face a little above the middle.
- **Backdrop:** a glow of the character's main colour, dark at the edge.
- **Ring:** 11 px, lit along its middle, in the character's side: blue for heroes, red for villains, grey for bystanders, agents and secret identities (so no ring gives one away), dark grey for someone unknown. A 2 px steel line inside it.
- **Source:** the character's figure here; with no figure, the user's own token, cut to the disc and framed the same.
- **Name:** `tokens/<figure id>.webp`, in the same tag as its figure. A character who changes sides gets a second token named for the side (`foxbat-hero.webp`).

## Names

A file's name says who or what it is:

- `figures/howler.webp`: a character, by the id the sheet uses.
- `figures/susan-sonderheim.webp`: a person, by that person's name.
- `figures/police-female.webp`, `figures/jim-robbins-ranger.webp`: another kind or look takes another word.
- `figures/silhouette-hooded.webp`: a stand-in for someone the viewer can't make out, by its shape.
- `tokens/howler.webp`: that figure's face in a round frame, a map token, by the figure's name.
- `locations/city.jpg`: a location, by the id the sheet uses.
- `widgets/strike.webp`: an object a widget wears, neutral grey.
- `launchers/pistol.webp`, `launchers/pistol-front.webp`: a launcher's back and front, by the id the sheet's catalog uses.
- `controls/per.webp`: a control's painting, by the id the sheet's catalog uses.
- `widgets/masks/strike-primary.png`: which part of that picture takes a colour, by its alpha, cut to the same size and crop.

All lowercase, as the addresses are case-sensitive.
