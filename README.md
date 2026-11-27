# champions-art

Art for a private Roll20 character sheet: locations and figures. The sheet's CSS loads these files by address.

Addresses always name a tag, never a branch, so a released sheet's art can't change under it:

    https://raw.githubusercontent.com/robopuffin/champions-art/<tag>/locations/city.jpg

- `art-6`: fourteen locations and thirty-three figures. `BRIEF.md` says how the locations were made.
- `art-7`: adds Howler's three colour masks and thirteen objects for the sheet's widgets, each with three.
- `art-10`: adds Ogre and Pulsar, the colour kit's two drawings as painted, cut head to sole at 320 px. From here a look is a finished picture, coloured before it is published; a character may have a few variants, each its own file.
- `art-12`: newer paintings of Foxbat, Doctor Destroyer and Esper; first drawings of Black Harlequin and Gauntlet; twenty-eight villains from the books; six variants (`foxbat-aims`, `dr-destroyer-comic`, `black-mamba-scaled`…); six silhouettes for someone unseen or unknown; and `tokens/`, a round token of each figure's face for the map, 280 px.
- `art-13`: `plasmoid` is now the twin-core painting (the 4e look), the earlier one kept as `plasmoid-prismatic`; Armadillo (his 4e look); `bound-sun` and `prominence`, the two sun paintings, a designed character's two forms (its name the user's to confirm); Howler's colour masks removed (nothing recolours since `art-10`).

## Names

A file's name says who or what it is:

- `figures/howler.webp`: a character, by the id the sheet uses.
- `figures/susan-sonderheim.webp`: a person, by that person's name.
- `figures/police-female.webp`, `figures/jim-robbins-ranger.webp`: another kind or look takes another word.
- `figures/silhouette-hooded.webp`: a stand-in for someone the viewer can't make out, by its shape.
- `tokens/howler.webp`: that figure's face in a round frame, a map token, by the figure's name.
- `locations/city.jpg`: a location, by the id the sheet uses.
- `widgets/strike.webp`: an object a widget wears, neutral grey.
- `widgets/masks/strike-primary.png`: which part of that picture takes a colour, by its alpha, cut to the same size and crop.

All lowercase, as the addresses are case-sensitive.
