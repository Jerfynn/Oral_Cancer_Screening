# OralCheck (prototype)

Click-through design prototype for a phone app that would screen photos of the mouth for signs of
oral cancer. It shows the planned flow: start screen, camera framing guide, a loading screen and a
result screen.

**It does not analyse anything.** There is no camera access and no model; the result screen picks
"healthy", "suspicious" or "uncertain" at random so each design can be seen. Do not use it to check
your health. See a dentist or doctor about any mouth ulcer, patch or lump that does not heal within
three weeks.

## Run

Open `index.html` in a browser. It loads Tailwind CSS and the Inter font from their CDNs.

## Next steps for a real version

- Use the phone camera (getUserMedia) and capture the framed area
- Train and validate an image model on a labelled clinical dataset
- Clinical evaluation before showing any result to users
