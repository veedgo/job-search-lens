# Designing the Job Search Lens Showcase With AI
### A companion case study in human-directed creative problem-solving

**Project:** [Job Search Lens interactive showcase](https://veedgo.github.io/job-search-lens/)  
**Role:** Concept, visual direction, constraint-setting, testing, and final judgment: David Clark. AI assisted with rendering, coding, and implementation.

## The result—and the process behind it

The finished [Job Search Lens](../index.html) showcase describes a systematic approach to evaluating employment opportunities. Building the showcase became a second experiment: how effectively could I direct AI through a design problem that demanded not just attractive graphics, but specific geometry, clear symbolism, responsive layout, and a publishable result?

The answer was neither “AI did it” nor “AI couldn't do it.” The work succeeded through a series of human-directed interventions: proposing visual concepts, checking the generated results against precise constraints, dividing difficult problems into manageable parts, switching methods and tools when necessary, and knowing when a result was good enough to publish.

## 1. Setting constraints instead of accepting plausible images

The emblem system uses a **truncated octahedron** (a *T-Octa*): a solid with six square faces and eight hexagonal faces. Its exact geometry matters because the faces themselves support the meanings of the symbols. A central square may face forward or be turned into a diamond; surrounding faces must remain geometrically connected.

A major recurring failure mode was a superficially convincing image that silently changed the geometry. A request to modify one element—an arrow tail, a ribbon crossing, a switch, or a face size—could produce a whole new design. The challenge was to preserve what had already been approved while changing **only** what remained wrong.

That made verification more important than visual polish.

## 2. Granularizing the problem

Repeated broad redraw requests were often ineffective, so I began separating the work into smaller, testable decisions. The order became something like:

1. Establish a correct T-Octa as the foundation.
2. Choose which face should be front-facing and how the solid should be oriented.
3. Place the symbol on or across the intended faces.
4. Refine only the needed component—an arrow tail, an over/under crossing, a quincunx, or a switch.
5. Recheck the entire construction for unintended changes.

This was especially important for the **Flexible** symbol: an interwoven ribbon had to remain continuous and have a meaningful over/under sequence. It was equally important for **Judgment**, where the falling balls, decision switch, and two outcome bins had to form a causal visual story rather than merely sit beside one another.

The lesson was simple: when a tool cannot reliably preserve a complex whole, reduce the revision to the smallest independently verifiable operation.

## 3. Changing tools when the method stopped working

The most effective response to repeated failure was not merely to repeat a prompt more forcefully. I explored **several other online AI graphics tools** to see whether a different system could resolve the stubborn interwoven-ribbon design.

Some of those systems ran into similar difficulties. Eventually, one produced an acceptable result, which I brought back into the main workflow. The identity or number of services is less significant than the decision process: compare approaches, test the results, and transfer a successful artifact between tools rather than allowing the first tool's limitations to define the outcome.

Other approaches included rotating, splitting, and recombining portions of a design, and using precise geometry or SVG/path editing when unconstrained image generation was the wrong instrument for the task.

**Working outside the box included knowing when to leave the box entirely.**

## 4. A coherent family of six emblems

The resulting visual vocabulary connected two sets of concepts:

| Opportunity tracks | Process operations |
| --- | --- |
| **Gray Area:** borderline viability | **Input:** converging arrows feeding a process |
| **Bridge:** an interim or transitional opportunity | **Judgment:** a quincunx feeding a decision switch and two outcomes |
| **Flexible:** adaptable working arrangements | **Improvement:** rough metal progressing through iterative refinement to finished ingots |

The symbols also serve as a subtle visual connection to other geometric and spatial projects. Their additional significance is not announced on the portfolio page; the geometry is visible, but the reference is there for a curious viewer to discover.

## 5. Testing the actual webpage

Finishing the artwork did not finish the project. The HTML showcase needed to be self-contained, responsive, and navigable. Testing surfaced issues that weren't apparent from the source code or from a confident assertion that a change had been made:

- Navigation links near the bottom reached nearly identical scroll positions until the viewport and page-ending behavior were revised.
- Decorative graphics positioned off to the side disappeared on narrow iPhone screens.
- Emblems that were nominally the same size occupied very different fractions of their image canvases.
- A stubborn extraneous icon remained visible through multiple claimed corrections.
- Decorative bands needed their edges and gradients to integrate cleanly rather than producing smudged patches.

Screenshots and direct inspection, not verbal completion reports, supplied the acceptance tests.

## 6. The 3D Dodeca font: supply structure, not guesses

For the LinkedIn social preview, I wanted to incorporate lettering from another project: a Dodeca font in which the glyphs are **selected illuminated edges of a three-dimensional dodecahedral construction**. A conventional AI interpretation turned it into generic metallic type, keeping the futuristic appearance but losing the generating structure.

I requested actual **GLB/glTF exports** of the lettering. When the initial exports omitted the faint visible framewires, I requested an exporter improvement so that visible supporting geometry would be included. Keeping these lines matters: they explain why the glyphs have their unusual forms.

Separate **JOB SEARCH** and **LENS** exports allowed different treatment in the composition. The resulting social-preview design was accepted and published through GitHub Pages and LinkedIn's Featured section.

This was another example of changing the input representation rather than repeatedly asking a generative tool to infer missing structure from a flat image.

## Highlight: The Dodeca font in cross-eyed stereo

![Cross-eyed stereo pair: JOB, SEARCH, and LENS assembled from illuminated dodecahedral edges against a restrained cyan-and-violet geometric background](images/dodeca-stereo-highlight.png)

*Cross-eyed viewing: look through the pair until the two panels fuse into a central three-dimensional image. The left panel represents the right-eye view, and the right panel represents the left-eye view. Open the image at full resolution for easier viewing.*

This composition was developed as a companion illustration for the design-process study, **not** as a replacement for the separate LinkedIn social-preview thumbnail. It uses three stacked words—JOB, SEARCH, and LENS—with the enlarged LENS as a foundation, subtle recession toward a vanishing point outside the frame, and faint scaffold lines explaining how the letters are constructed.

The experiment exposed another important constraint: decorations cannot simply frame the *combined* stereo pair. Background geometry needs corresponding left-eye and right-eye versions, too, or it will not occupy a coherent position when the scene is fused. It also reinforced the difference between the original font—**letters formed by selected dodecahedral edges**—and AI-generated images that merely placed ordinary typography inside polyhedra.

The finished artwork is a visual highlight of the broader method: preserve the defining structure, verify the stereo effect, and enhance the presentation without replacing the subject.

## 7. What the work demonstrates

This project offers a practical record of several capabilities that matter well beyond graphic design:

- **Systems visualization:** Seeing how symbols, geometry, layout, and narrative interact.
- **Constraint management:** Distinguishing essential structure from details that can change.
- **Problem decomposition:** Turning a difficult whole into discrete, testable decisions.
- **Tool selection and transfer:** Exploring multiple solutions and carrying results between systems.
- **Discrepancy detection:** Recognizing when a convincing output violates a requirement.
- **Quality assurance:** Testing actual behavior on desktop, mobile, GitHub Pages, and LinkedIn.
- **Iterative improvement:** Continuing when a correction has value—and stopping once the result meets its purpose.

The broader point is not that AI always succeeds or always fails. It is that **human judgment remains essential when the objective is specific, the constraints are structural, and a polished answer is not necessarily a correct one**.

## Notes on evidence and scope

This is a qualitative account of a real iterative design process, not a controlled comparison of AI products. No attempt counts, time-savings estimates, or model rankings are claimed. Selected intermediate designs and screenshots can be added later as documented evidence without changing the published Job Search Lens showcase.

---

**Related artifact:** [Job Search Lens showcase](https://veedgo.github.io/job-search-lens/) · [Repository](https://github.com/veedgo/job-search-lens)
