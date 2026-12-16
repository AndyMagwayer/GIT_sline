# GIT_sline

## Wiring the animation into a preview

The checked-in HTML is a fragment, not a standalone preview: it contains no stylesheet `<link>`. Load the [markup](index.html) and [stylesheet](main.css) together in an HTML/CSS playground. The tilted `.surface` carries the wave layers; the two clipped loader layers draw the dark shape and its shadow. Adjust `--spd` to change the shared cycle without retiming each keyframe rule.
