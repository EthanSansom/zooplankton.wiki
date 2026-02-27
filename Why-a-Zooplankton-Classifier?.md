## Motivation

The Ontario Ministry of Natural Resources (MNR) is a world leader in aquatic monitoring, with advanced surveying methods for larger fish species. However, the Ministry's ability to survey smaller aquatic live (e.g. Zooplankton) is less mature.

Why **zooplankton:** Lake whitefish stocks are declining and/or not meeting expected growth targets, but we *don’t know why*. Current populations in Lake Huron (for example), which are important for surrounding fisheries, are in decline. As whitefish consume zooplankton at important stages in their lifecycle, the MNR is investigating the following:

- “Is the loss/disruption of spring plankton bloom causing mismatch between larval fish and their zooplankton prey?”
- “Is reduced zooplankton availability causing slow growth of larval fish?”

Additionally, the government is investigating increasing the larval whitefish stock (costly, $100K - millions). See this documentary for details: https://www.youtube.com/watch?v=xGrv-9Q7s2U.

## Work to Date

MNR uses flow cytometry to take photos of zooplankton in a water sample, meaning researchers no longer have to count zooplankton manually. The MNR also has access to CNN zooplankton images classifiers (see: https://github.com/sofiar/Analysis_zooplankton) currently in production.

## Goal

The Ministry is interested in a hierarchical zooplankton classifier which can, for example, predict the *Group* and *Species* of a pictured zooplankton. More broadly, MNR is interested in an extensible model that is suitable for a variety of research questions, to replace the development of purpose-built classifiers. This will assist in the whitefish inquiry mentioned above as well as future investigations (e.g. water acidity monitoring).
