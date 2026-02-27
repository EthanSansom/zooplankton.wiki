## Architectures

The team met to share planned architectures and some preliminary results. Briefly, the proposed architectures are:

**CNN + RNN Classifier:**
A fixed-weight CNN (Resnet18) encodes the image and an RNN predicts the path along the taxonomy (e.g. "Zooplankton", then "Copepoda", and so on).

**Local Classifier per Level (LCL) with ViT:**
A Vision Transformer (ViT) is used to classify each level of the hierarchy (e.g. "Zooplankton" vs. "Not Zooplankton", "Copepoda" vs. "Rotifer" vs. "Cladocera", "Bomsina" vs. ... vs. "Calanoid") separately. During training, contradictions are not taken into account (e.g. can predict a "Non-Zooplankton > Rotifer") and during inference contradictory child classes are masked based on the predicted parent class (e.g. if "Non-Zooplankton" then any "Rotifer" probability is set to 0 and redistributed to "Non-Zooplankton" child classes).


**Local Classifier per Parent Node (LCPN) approach with CNN:**
A fixed-weight CNN (e.g. Resnet18) multi-class classifier is trained separately for every parent node (e.g. a "Cladocera" classifier is trained only on Cladocera sub-classes: Bosmina, Daphnia, Holopedium). This would require 5 classifiers for the taxonomy below, as the tree has 5 parent nodes (note that Rotifer has no children).

<img width="637" height="322" alt="Screenshot 2026-02-27 at 3 02 00 PM" src="https://github.com/user-attachments/assets/06b5ade7-4c85-4e5c-a2e1-929622d6262a" />

 During inference, the highest confidence parent prediction determines which child model to use (e.g. if the "Zooplankton" classifier predicts "Clodocera" with 70% confidence, then the "Cladocera" classifier produces the next prediction).

## Plan (Tentative)

Each collaborator will continue developing their model(s) within an independent repository. Once complete, the repos will be combined and (time permitting) a methods paper will be written to describe each approach and compare results.
