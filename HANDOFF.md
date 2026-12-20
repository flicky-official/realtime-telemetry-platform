PASTE BLOCK
Goal: realtime telemetry demo (simulator -> Mosquitto MQTT -> browser HUD).
Just done: restyled docs/architecture.svg to the new dark palette (one cyan accent) and recoloured the README badges.
Works: SVG parses as XML and renders with rsvg-convert.
Next: look at the rendered diagram by eye and confirm you like it.
Broken: nothing known.

# Goal
Restyle architecture diagram and README badges to the new palette.

# Done (VERIFIED)
- docs/architecture.svg: bg #050505, text #f5f7fa, boxes #101318 with white 0.2 stroke, accent #6fe3f5 on main arrows and port labels, planned daemon box and arrow dashed #f5f7fa 40%. 1px lines, capital labels, letter-spacing 0.14em. XML parse OK; rsvg-convert OK.
- README: license badge fixed (the doubled word came from the old one-colour URL; now label "license" value "MIT"), flat-square, labelColor 101318, value 6fe3f5. MQTT and Docker badges matched. CI badge untouched.

# In progress
Nothing.

# Broken or unknown
- UNVERIFIED: visual look (PNG not viewed by eye). Rendered letter-spacing in other viewers may differ.
- UNKNOWN: the "doubled license text" is not visible in the markup; the shields.io image may render it differently on GitHub. Check on GitHub.

# Decisions
- Added a second arrow marker (arr-planned) so the planned arrow head is dashed-grey, not cyan.
- Mixed-case box titles left as is (only small labels capitalised).

# Git state
Branch main, local commit only, not pushed.

# How to run tests
python3 -c "import xml.dom.minidom as m;m.parse('docs/architecture.svg')"
rsvg-convert docs/architecture.svg -o /tmp/arch.png

# Exact next step
Open /tmp/arch.png (re-render first) and review the look.

# Do not touch
LICENSE, CI workflow badge URL.
