# Annotated images, schematics, and panels

These cases are hypothetical. Distinguish a supplied source image, a diagram drawn from a description, and a proposed panel layout. Only a source image can establish what was visible when that image was taken. A generated illustration can show a concept if its illustrative role is clear.

## 1. Annotated screenshot or photograph

Use a callout when a reader has to locate a specific control, part, or visible feature. Start with the supplied image. Confirm the version, view, and orientation if those facts affect identification. Give each arrow or leader line a single unambiguous endpoint. Offset labels from the feature they identify, preserve nearby landmarks, and use readable contrast. The caption or description should identify the feature in words when readers cannot rely on color or position alone.

Suppose an analyst supplies a screenshot of a review queue containing a top-right “Export” control, an “Unreviewed” filter above the rows, and a status badge inside each row. The analyst wants a guide to exporting only unreviewed cases. Put callout 1 beside the filter and callout 2 beside the export control. Keep the active filter and button text visible. A useful caption is “The reviewer selects Unreviewed (1) and uses Export (2) to download the filtered cases” if the supplied workflow confirms that Export honors the filter. If the screenshot establishes only which controls exist, limit the caption to their names and positions.

Pointing to a row's status badge would send the reader to the wrong element, even though the badge and filter both display “Unreviewed.” The two annotations identify the control the reviewer changes and the control the reviewer uses next.

## 2. Physical schematic, cross-section, or inset

Use a schematic to show spatial relationships that a photograph hides. Specify the viewpoint, identify major surfaces or parts, and mark a section cut or enlarged region on its parent drawing. Distinguish an exploded view, which separates parts for visibility, from the position those parts occupy when assembled. Draw a scale bar only if the source provides calibration or dimensions that apply to the displayed view. Recheck scale after resizing. [PLOS Biology, Creating clear and informative image-based figures](https://journals.plos.org/plosbiology/article?id=10.1371%2Fjournal.pbio.3001161)

An equipment guide supplies a front view and section drawing of an enclosure. The front view shows a cover. The section drawing shows the retaining clip behind its top edge. The user needs to locate the clip. Mark the section line on the front view, indicate the direction of view, and put a leader line on the clip in the section view. If distance is irrelevant and the source gives no dimensions, the caption can identify the drawing as schematic.

A front-view callout drawn over the cover could suggest the clip is visible from outside. The two linked views tell the reader both where the section was taken and which side of the cover conceals the clip. Do not infer removal instructions from a drawing that only establishes location.

## 3. Matched before-and-after images

Use paired images when readers need to identify a visible change across two states or times. Check that each panel shows the intended object or clearly identified comparison objects. Preserve the same orientation, field of view, and enlargement when they matter to comparison. Label the time or condition directly. A visible change justifies a descriptive statement; its cause requires separate evidence.

Suppose a technician photographs the same printed test sheet before and after cleaning a scanner window. The earlier image shows a dark vertical stripe, and the later image lacks it. Match the crops using the identical printed page border. Label the panels “A. Before cleaning” and “B. After cleaning.” A caption can say “The stripe visible beside the left page border in A is absent from the corresponding region in B.” 

If the second crop excludes the left border, readers cannot tell whether the stripe disappeared. Restore the corresponding area, or state that the later photograph does not show the area needed to assess the change. Before-and-after timing identifies the order of events. One pair of photographs does not isolate cleaning from other changes between scans.

## 4. Multipanel figure

Use panels when each view supplies evidence for a shared point and the reader benefits from seeing them together. Name the job of each panel before assembling the figure. Label panels in reading order, refer to those labels in the caption, and define symbols once where they apply throughout. Each panel needs its own units, scale, or legend if the conventions differ. A numbered figure may contain a workflow in one panel and a chart in another. Use [Charts](../../visual-charts/SKILL.md) for the plotted data. [PLOS ONE, Figure captions](https://journals.plos.org/plosone/s/figures)

Suppose a research team asks how disagreement between two coders affected the published count of requirement additions. Both coders assess the same 40 edits. They agree on 32 and disagree on eight. Of the 32 agreed edits, both classify 20 as additions. A third reviewer classifies five of the eight disputed edits as additions. The final count of additions is 25.

- **Panel A, classification procedure.** Show all 40 edits entering independent coding. Branch to “32 agreements retained” and “8 disagreements sent to reviewer.” Bring the branches back together when final labels are assigned.
- **Panel B, final additions by source of classification.** Draw two bars on the same count axis starting at zero. Label them “Agreed additions” (20) and “Additions after review” (5). Both bars represent final additions, disaggregated by how their labels were assigned.
- **Caption.** “Panel A shows how the team assigned final labels to 40 edits. Panel B shows that 20 of the 25 additions came from agreement between the first two coders and five came from review of disputed edits.”

Labeling the second bar “Disagreements” would make its value of five appear to contradict the eight disputed edits in panel A. The panel label distinguishes all disputed edits from the subset whose final label was addition. The caption supplies the connection a reader needs to interpret the two panels together.

## Captions, source credits, and text alternatives

A title identifies the figure. A caption supplies the information readers need to interpret the labeled features, conditions, symbols, or panels. Place attribution where the venue expects it, retaining which image, panel, or diagram it covers. A text alternative gives readers access to meaning encoded by appearance or position. For example, the short alternative for the multipanel figure may identify a coding workflow and a breakdown of final additions. A nearby accessible description can give the branch counts and the final calculation. If equivalent accessible text already appears nearby, point to it using the format's supported method. The reader should have one usable account of the information. [W3C, Complex Images](https://www.w3.org/WAI/tutorials/images/complex/) · [PLOS ONE, Figures](https://journals.plos.org/plosone/s/figures)
