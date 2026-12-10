# Protein synthesis explorer

An interactive, animated explainer of protein synthesis for biology students.

- **Transcription:** RNA polymerase unzips DNA (A, T, C, G) and builds mRNA (A, U, C, G) from the template strand.
- **Translation:** tRNAs pair their anticodons with mRNA codons in the ribosome's A site, peptide bonds join the amino acids, and a release factor ends translation at the stop codon.
- **Quiz mode:** "I'll pick the tRNA" makes you choose the correct tRNA for each codon.
- **Genes:** three example genes plus a random one, each with a start codon, 5 coding codons and a stop codon.

It is a single static file (`index.html`) with no build step and no dependencies apart from Google Fonts.

## Run locally

Open `index.html` in a browser.

## Deploy

**Render:** New > Blueprint, pick this repository; `render.yaml` sets it up as a free static site.
Or New > Static Site, with an empty build command and publish directory `.`.

**GitHub Pages:** Settings > Pages > Deploy from a branch > `main` / root.
