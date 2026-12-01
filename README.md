# Homologous Shelfmark Rails Linking Chalkboard and Notebook for Gaze-Addressed Copying

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Educational Accessibility](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=educational-accessibility)

---

### Why We Invented This Technology
Every time a student copies from a classroom board they look up, re-find their place in a wall of text, hold a chunk in memory, look down, refocus and re-find their place on paper, dozens to hundreds of times per lesson. Roughly 1.5 billion school-age learners worldwide do this daily (my order-of-magnitude estimate, not a measured figure), and it hits hardest for students with dyslexia, uncorrected refractive error or focusing problems, slow handwriting, or a seat at the back. One optometry clinic page puts accommodative insufficiency alone at 2-8% of school-age children, without citing a primary source. The search found no study measuring the time lost, so the sizing below is an assumption: a few seconds per glance compounds into minutes per lesson, plus copying errors and unfinished notes. The usual accommodation, a printed desk copy, depends on printers, paper and teacher preparation time that most of the world's chalkboard classrooms do not have, so affected children fall behind for a mechanical reason unrelated to ability.

### The Innovation
## Abstract
Board copying is slow because each return glance triggers a serial search through look-alike text lines. This concept removes the search by giving the board and the notebook the same two-dimensional locator code, borrowed from archival shelfmarks and line-for-line (diplomatic) transcription. Coloured baseline "rails" on the board are divided into eight coded segments per row, and the code sequence shifts three steps on each successive row. A reusable underlay beneath the notebook page carries the identical pattern at page scale. Whatever code lies under the pen tip is also the nearest instance of that code at the student's place on the board. The pen tip becomes a personal, zero-power cursor for the far surface.

## Background & Prior Work
Existing remedies either avoid the task (handouts, desk copies, tablet board cameras, photographed boards) or thin out the search without addressing it. Dyslexia guidance recommends alternating chalk colours line by line and numbering lines ([Dyslexia Parents blog](http://dyslexiaparents.blogspot.com/2010/01/copying-from-board.html)). Teachers tint individual sentences ([ProTeacher thread](https://proteacher.net/discussions/showthread.php?t=570013)), box off a board region, or mask text ([OT Toolbox](https://www.theottoolbox.com/omitting-letters-words-and-numbers-when/)). Coloured-band writing papers ([US 4,268,256](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4268256); [US 6,302,696](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6302696)) guide letter placement only and have no board counterpart. The artist's grid method ([US 8,002,550](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8002550)) puts identical plain grids on source and drawing paper, but the cells are indistinguishable and must be counted.

None of these lets a single visual feature at the pen tip address the far surface. Row colour and line numbers repeat or need reading, and nothing on the page mirrors them, so the student must still carry the place in working memory across the gaze shift.

## Competitive Landscape & Strategic Edge
Ed-tech vendors address board access with capture (document cameras, interactive panels, phone scanning) or individual assistive devices (distance video magnifiers). Stationery firms sell handwriting-formation papers. Both lines assume either electronics or printed consumables, which excludes chalkboard classrooms. The blind spot is treating place-loss as a vision or attention deficit in the learner. It can instead be treated as a missing address system on the board, the same problem archives solved with shelfmarks, foliation and line-preserving transcription. A passive code applied once per board (coloured tape) plus one reusable card per student has no power, connectivity or recurring cost, and can be made locally. That is a different cost class from every incumbent.

## Core Concept
**Board panel.** A writing panel 2.0 m wide by 1.2 m high is ruled into R = 12 rows at 100 mm pitch. Under each baseline runs a rail, a 19–20 mm band of matte paint or standard 19 mm coloured PVC insulating tape. Each rail is divided into C = 8 segments of 250 mm, roughly one word of 50 mm-wide board lettering. Each segment carries one of eight codes k ∈ {0…7}. The preferred code set is four colour-vision-deficiency-tolerant hues (for example yellow, sky blue, vermilion and bluish green from the Okabe–Ito palette, checked against the board colour), each in two line styles: continuous, or dashed at 50 mm on and 50 mm off. Eight distinct hues may be used where the substrate allows.

**Locally unique tiling.** Codes are assigned by

k(r, c) = (c + 3r) mod 8, with r = 0…11 and c = 0…7.

Each row is therefore the previous row shifted three segments, giving diagonal code stripes. Solving Δc + 3Δr ≡ 0 (mod 8) gives the nearest repeats of any code:

| Row offset | Column offset | Distance on board |
|---|---|---|
| ±1 row | 3 columns | ≈ 757 mm |
| ±2 rows | 2 columns | ≈ 539 mm |
| ±3 rows | 1 column | ≈ 390 mm |

A return glance that lands within about 190 mm of the true place (half the minimum repeat distance) finds exactly one nearest segment with the remembered code. One pre-attentive feature thus fixes row and column together. A column-constant colour scheme cannot detect a line-skip error, which is the classroom form of scribal "eye-skip". This tiling exposes it immediately, because the expected code is absent at the landing point.

**Hierarchical row tags.** Both margins of the panel carry archival-style location tags. The 12 rows form three "shelves" of four, separated by a heavier divider line. Each shelf has a shape (triangle, circle, square) and each row shows one to four of that shape. Both levels stay within the subitizing range of four or fewer, so a row is identified without counting or reading numerals. The tags handle line starts and resolve any rare ambiguity. Wider boards carry several panels, each with a panel glyph, extending the hierarchy to panel, shelf, rung and segment.

**Page-side homologue.** Each student has a reusable card underlay (A5, about 200–300 gsm, or laminated paper) placed under the current page. It carries two 12-row blocks at 8 mm pitch to coincide with ordinary ruling. The rails are 2.5–3 mm saturated bands in eight segments using the same k(r, c) and line styles, with the same row tags in the margin. Dark saturated guide lines show through typical 50–70 gsm exercise paper, the principle of the letter-writing guide sheet.

The mapping is topological (cell to cell), not geometrically similar, so page proportions are free. Underlays come in three line lengths: 120, 144 and 176 mm, giving segments of 15, 18 and 22 mm. In a one-time handwriting gauge step, the student copies a calibration line filling all eight board segments and keeps the underlay on which their natural handwriting ends in segment eight.

**Method of use.**
1. The teacher writes on the rails and breaks lines at the panel edge.
2. The student copies line for line, with the same line breaks, as in diplomatic transcription.
3. After writing a chunk, the code under the pen tip in its tagged row is the board address of the next word.
4. On looking up, the student takes the nearest matching rail segment and resumes.

No clip, pointer or mental note is updated, because writing itself advances the cursor. Proportional drift from handwriting variation is bounded: every line start re-registers exactly, and a one-segment error lands one word away in the correct row.

**Optional embodiments.**
- **Strict facsimile.** For learners with severe tracking difficulty, each board segment's content starts at the corresponding page segment boundary, giving exact registration at the cost of uneven spacing.
- **Board only.** With no underlay, the student holds a single categorical label ("dashed blue, two circles") instead of a spatial position.
- **Opaque paper.** A 15-segment rail ruler with repeating code sequence is laid below the writing line. Its row marks sit at offsets 3r mod 8 segments and are aligned to the margin on each new line.
- **Pre-printed books.** Exercise books are printed with the tiling.
- **Whiteboards.** Rails are made from coloured tape or magnetic strips.

## Physics & Logical Feasibility
The system is passive, so only visual-angle limits apply. At 8 m a 19 mm rail subtends about 8 arcmin in thickness and each 250 mm segment about 1.8° in length. The 100 mm dash period is about 43 arcmin (about 1.4 cycles per degree), far inside luminance resolution. Line style therefore stays legible where small-field colour discrimination weakens, and the redundancy also serves colour-deficient learners. Colour feature search is spatially parallel (Treisman & Gelade, 1980; Wolfe, 1994), which is the basis for expecting search-free re-acquisition.

The tiling distances follow from modular arithmetic as shown. The critical assumptions are that memory-guided return-glance error is usually below about 190 mm on the board (roughly 1.4° at 8 m, 2.7° at 4 m), which is an unverified design estimate, and that students keep line-for-line layout. Ocular refocusing between far and near is physiological and is not removed. The claim is limited to eliminating the re-finding search.

## Implementation Readiness & Key Constraints
All components exist: coloured PVC tape or paint, masking tape, card stock and colour printing or crayons.

1. Publish the tiling table, tape layout jig and printable underlays in three widths as open templates (weeks).
2. Build prototype boards and run within-subject classroom timing with video or low-cost eye tracking, comparing plain board, alternating-colour lines and shelfmark rails (3–6 months).
3. Tune rail thickness, hue set and shift constant per board colour and room depth, then issue a one-page teacher protocol (6–12 months).

Constraints:
- Chalk dust and erasing may dull rails, so tape gloss and durability must be checked.
- Teachers lose some free-form board space, so a panel should occupy only part of the board.
- Thick or both-sides-inked paper reduces show-through, hence the ruler and pre-printed variants.
- Diagrams and mathematics do not map to line-for-line transcription.

## Utility & Purpose
The concept targets the re-finding component of every far-to-near glance for any student copying text from a board. The largest expected benefit is for learners with dyslexia, oculomotor or accommodative difficulties, uncorrected refractive error or attention difficulties, who currently lose lines, omit words and fall behind. Because the code is on the classroom surface, it is a universal-design measure that needs no diagnosis, no individual device and no singling out. It serves chalkboard classrooms where handouts, projectors and tablets are unavailable. Immediate uses are primary and secondary note copying, language classes with unfamiliar scripts, and examination halls where questions are written on a board.

## Potential Applications & Impact
Beyond schools, the same homologous tiling applies wherever a person transfers information between a distant display and a near workspace:
- Adult literacy classes.
- Archival and palaeographic transcription from a mounted original to a transcript sheet.
- Music copying.
- Data transcription from wall charts.
- Vision therapy and occupational therapy copying exercises, where the tiling gives a graded, measurable task.

Publishers could print tiled exercise books, and board makers could add rails at the factory.

As an enabling layer, a shared locator code gives teachers a spoken reference ("start at two squares, solid yellow"). It gives researchers a simple instrument for measuring copying behaviour by cell, and gives later digital tools a common coordinate system for board content. Open publication keeps the tiling rule, row-tag hierarchy and gauge procedure free for any ministry, non-profit or printer to adopt.

## Market/Adoption Feasibility (If Applicable)
Estimated material cost is low. Twelve 2 m rails need about 24 m of tape in four colours, likely a few US dollars per board. A printed card underlay likely costs a few cents and lasts a school year or more, and students can hand-colour it from a template where printing is unavailable. Installation takes about an hour with a spacing jig. Adoption barriers are teacher habit, curriculum authorities' stationery specifications and the need for local evidence. Enablers are zero recurring cost, no training beyond a short demonstration, compatibility with existing ruled exercise books, and distribution through textbook and stationery supply chains.

## Risk & Counterarguments
- Younger children may not hold line-for-line discipline, which degrades column registration. Row registration and line-start resynchronisation should still hold.
- Coloured rails may add visual clutter or distract some learners. Evidence for colour interventions in reading is mixed, so benefit must be measured, not presumed.
- Return-glance error may exceed the tiling's uniqueness radius in deep rooms, which would require longer segments.
- Colour-deficient students depend on the line-style channel.
- Critics may argue copying should simply be reduced. Where it persists, removing its friction remains worthwhile.
- No safety or regulatory issues are foreseen. Low-odour paints should be used.

## Open Questions & Future Research Directions
- What is the measured distribution of return-glance landing error by age, distance and gaze angle, and what shift constant and segment length best suit it?
- Does the pen-tip cue work in peripheral vision before the gaze shift begins, or does it need a brief fixation?
- How much of the per-glance cost is search and how much is refocusing in each learner group?
- Can the tiling extend to two-dimensional content such as diagrams, tables and equations through cell-addressed panels?
- Which non-colour code sets (texture, tick orientation) work for monochrome printing?
- How does the scheme adapt to right-to-left and vertical scripts?

Longitudinal studies should test effects on copying accuracy, fatigue and note completeness.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis of archival shelfmark addressing and diplomatic transcription with pre-attentive visual coding. The closest prior art found is alternating line colours with line numbering on the board only ([blog](http://dyslexiaparents.blogspot.com/2010/01/copying-from-board.html)), identical uncoded grids on source and paper for drawing ([US 8,002,550](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8002550)), and matched far and near colour grids used as a perception exercise ([Color Copy Grids](https://www.teacherspayteachers.com/Product/NO-PREP-What-Do-You-See-Color-Copy-Grids-4070015)). Three things are new relative to these:
1. The same shifted tiling k = (c + 3r) mod 8 on board and page, so one feature encodes row and column and exposes line skips.
2. The pen tip acting as the far-surface cursor through a show-through underlay.
3. Subitizable hierarchical row tags combined with handwriting-gauge underlay selection.

Three searches found no disclosure of these; the search was limited and is not exhaustive.

## References & Prior Art Checks
- Treisman, A., & Gelade, G. (1980). A feature-integration theory of attention. *Cognitive Psychology*, 12, 97–136.
- Wolfe, J. M. (1994). Guided Search 2.0. *Psychonomic Bulletin & Review*, 1, 202–238.
- Kaufman, E. L., et al. (1949). The discrimination of visual number. *American Journal of Psychology*, 62, 498–525.
- Okabe, M., & Ito, K. Color Universal Design palette (recalled).
- [US 4,268,256](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4268256); [US 6,302,696](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6302696); [US 8,002,550](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8002550); [US 2,723,465](https://patents.google.com/patent/US2723465).

**Prior art searched:**
1. "copying from the board lose place dyslexia color-coded lines on whiteboard matching colored lines student paper". Used: [Dyslexia Parents blog](http://dyslexiaparents.blogspot.com/2010/01/copying-from-board.html), [Good Sensory Learning](https://goodsensorylearning.com/blogs/news/copying-notes), [US 4,268,256](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4268256).
2. "patent classroom board color-coded zones grid corresponding student writing paper same color coding locate position while copying from board". Used: [US 8,002,550](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8002550), [US 2,723,465](https://patents.google.com/patent/US2723465), [US 4,089,125](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4089125), [US 6,302,696](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6302696).
3. "far-point copying aid whiteboard grid matching scaled student paper same layout line-for-line colored column markers keep place near-far copying". Used: [Color Copy Grids](https://www.teacherspayteachers.com/Product/NO-PREP-What-Do-You-See-Color-Copy-Grids-4070015), [ProTeacher thread](https://proteacher.net/discussions/showthread.php?t=570013), [OT Toolbox](https://www.theottoolbox.com/omitting-letters-words-and-numbers-when/), [Davis OT handout](http://davisotdept.weebly.com/uploads/2/2/7/3/22733120/ot-davis__1_.pdf).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/homologous-shelfmark-rails-linking-chalkboard-and-notebook-for-gaze-addressed-copying)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-homologous-shelfmark-rails-linking-chalkboard-and-notebook-for-gaze-addressed-copying)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-homologous-shelfmark-rails-linking-chalkboard-and-notebook-for-gaze-addressed-copying)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Homologous-Shelfmark-Rails-Linking-Chalkboard-and-Notebook-for-Gaze-Addressed-Copying.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Homologous-Shelfmark-Rails-Linking-Chalkboard-and-Notebook-for-Gaze-Ad.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Homologous-Shelfmark-Rails-Linking-Chalkboard-and-Notebook-for-Gaze-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/DkDuIYUvwGKSMcJ99vicqdVnuo4-6fcITZoMNB3njHI)
- [View Implementation Guide on Arweave](https://arweave.net/UK9jMRvHpATk4lUyhqWWiAbF1PLnUqAwCSjU1sSQfGw)

**Suggested Citation:**
> Unpatentable.org (2026). *Homologous Shelfmark Rails Linking Chalkboard and Notebook for Gaze-Addressed Copying.* Defensive Publication Series.
> https://unpatentable.org/innovation/homologous-shelfmark-rails-linking-chalkboard-and-notebook-for-gaze-addressed-copying

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Educational Accessibility",
  "published": "2026-12-01",
  "arweave_main_tx": "DkDuIYUvwGKSMcJ99vicqdVnuo4-6fcITZoMNB3njHI",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "UK9jMRvHpATk4lUyhqWWiAbF1PLnUqAwCSjU1sSQfGw",
  "value_unlocked": "$12B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
