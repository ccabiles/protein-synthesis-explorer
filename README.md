# Protein synthesis explorer

An interactive, animated explainer of protein synthesis for biology students.

- **Transcription:** RNA polymerase unzips DNA (A, T, C, G) and builds mRNA (A, U, C, G) from the template strand.
- **Translation:** tRNAs pair their anticodons with mRNA codons in the ribosome's A site, peptide bonds join the amino acids, and a release factor ends translation at the stop codon.
- **Quiz mode:** "I'll pick the tRNA" makes you choose the correct tRNA for each codon.
- **Chain length:** a slider sets the protein to 5–20 amino acids (start codon, coding codons, stop codon).
- **Where in the cell:** a corner map highlights the nucleus during transcription, shows the mRNA leaving through a nuclear pore, then highlights the cytoplasm during translation.
- **Folding:** the finished chain folds into a shape set by its gene: Gene A an α-helix, Gene B a β-pleated sheet, Gene C a globular fold, Gene D a β-barrel (random genes get one of these).

It is a single static file (`index.html`) with no build step and no dependencies apart from Google Fonts.

## Run locally

Open `index.html` in a browser.

## Deploy

**Render:** New > Blueprint, pick this repository; `render.yaml` sets it up as a free static site.
Or New > Static Site, with an empty build command and publish directory `.`.

**GitHub Pages:** Settings > Pages > Deploy from a branch > `main` / root.
