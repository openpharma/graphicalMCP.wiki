# 2026/03/02

## Minutes

- FP shiny demo - visnetwork
  - visnetwork not static, js-based
  - visnetwork great for interactive
  - powerful for editing nodes and edges, esp. with context menu
  - **decision point**: visnetwork likely best option for shiny, will need alternate for static
- visualisation data format
  - visnetwork can export a viz format
  - gmcplite can export a viz
  - explore defining our own viz format that works across tools
- DR ggnetwork demo
  - ggplot-based, default & custom node locations, edge curvature/edges dodge each other
  - nodes can swallow arrowheads, edge labels can be vague
- additional feature idea: gganimate for rejection sequence

## Action Items

- All: Continue researching and tweaking your package of interest
- FP: Send visnetwork viz data object export, or reprex
- KA: Send gmcplite viz data object export, or reprex
- DR: Send ggnetwork script

## Attendees

- Keaven Anderson
- Frank Bretz
- David Robertson
- Friedrich Pahlke
- Dong Xi
- Ethan Brockmann


# 2026/01/30

## Minutes

- Re-introductions/role reminders
- Emphasis on graph visualization, possible test visualization for the future
- Current state
  - gMCPLite viz based on a group sequential design vignette by KA
    - **Action Item**: _KA to send vignette link_
      - https://merck.github.io/gMCPLite/articles/GraphicalMultiplicity.html
      - https://rinpharma.shinyapps.io/gmcp/
  - FP {shiny} + {visNetwork} demo
    - **Action Item**: _FP to send shiny app link_
      - https://rpact-alphagraph-poc.share.connect.posit.cloud/
  - DR {shiny} + {visNetwork} example
    - **Action Item**: _DR to send shiny app link_
      - https://mrc-bsu.shinyapps.io/20MRC_BSU_GraphApp/
  - TikZ (L<sup>A</sup>T<sub>E</sub>X) currently used by gMCP
- JSON as source of truth - Mobile between R object, Shiny state, exported static image, or REST API
- Monthly meeting cadence

## Action Items

- All: Fill out assigned column in [viz research wiki](https://github.com/openpharma/graphicalMCP/wiki/Visualization-research)
- FP: Research visNetwork, esp. static image capabilities
- KA: Research gMCPLite capabilities
- DX: Research TikZ capabilities (If you think it's appropriate)
- CD: Research ggraph capabilities
- DR: Research ggnetwork capabilities
- EB: Research igraph capabilities
- EB: Expand feature list (must have v nice to have)

## Attendees

- Keaven Anderson
- Frank Bretz
- David Robertson
- Chelsea Dickens
- Friedrich Pahlke
- Dong Xi
- Ethan Brockmann