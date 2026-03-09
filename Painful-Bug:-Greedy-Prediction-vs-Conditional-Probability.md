## Context

Consider a simple hierarchy from a subset of EMNIST classes `{O, Q, 0, C, l, 1}`:
- `root : [round, straight]`
- `round : [O, Q, 0, C]`
- `straight : [l, 1]`

The `LCPNModel` (Local Classifier per Parent Node Model) on this hierarchy has the following architecture:
- A shared feature extractor (e.g. a pre-trained Resnet18 backbone, without the classification layer)
- One linear classifier (head) per parent node: `root` classifier, `round` classifier, `straight` classifier

During inference, the model outputs probabilities from each head, e.g.
- `root : [round = 20%, straight = 80%]`
- `round : [O = 10%, Q = 20%, 0 = 40%, C = 30%]`
- `straight : [l = 70%, 1 = 30%]`

`LCPNModel` provides two methods for predicting a class from these probabilities: `predict_greedy()` and `predict_probability()`.

### Greedy Prediction

Starting at the `root` classifier, we predict the *child* class with the greatest probability. In the example above:
1. root : Highest prediction is `straight = 80%`, choose `straight` as the parent class
2. straight : Highest prediction is `l = 70%`, choose `l` as the child class
3. Return the predicted hierarchical class: `[straight, l]`.

### Probability Prediction

Starting at the `root` classifier, calculate the conditional probability of every node on the tree. The path with the greatest conditional probability is the predicted hierarchical label. For the example above:
- `[straight = 80%, l = 70%]` has a conditional probability of `80% x 70% = 56%` (**highest**)
- `[round = 20%, O = 10%]` has a conditional probability of `20% x 10% = 2%` (**lowest**)

The hierarchical class with the highest conditional probability is returned: `[straight, l]`.

## The "Bug"

Note that in the example above, the two approaches **Greedy** and **Probability** were consistent. With sufficiently accurate parent classifiers, 1-2 child classes will typically dominate the predicted probability distribution and the results of the **Greedy** and **Probability** approaches will be equivalent. 

Consider this extremely confident prediction:
- `root : [round = 100%, straight = 0%]`
- `round : [O = 100%, Q = 0%, 0 = 0%, C = 0%]`
- `straight : [l = 50%, 1 = 50%]`

In this case, the Greedy and Probability approaches are exactly equivalent. The conditional probability of non-round leaves (e.g. `l` and `1`) is set to `0%`, meaning the Probability algorithm effectively "chooses" paths in the hierarchy which pass through the `round` node as the only candidates.

**However**, the equivalence falls apart in the opposite case, when a model is extremely indecisive. Consider this un-confident prediction:
- `root : [round = 51%, straight = 49%]`
- `round : [O = 24%, Q = 25%, 0 = 25%, C = 26%]`
- `straight : [l = 51%, 1 = 49%]`

Observe that the `root`, `round` and `straight` classifiers are equally ambivalent about which child class is correct. In the `round` case, it's nearly a 4-sided die roll, while in the `root` and `straight` cases it's nearly a coin flip. Now, consider the results of the two algorithms:
- Greedy: `[round = 51% (highest probability), C = 26% (highest probability)]`, conditional probability is `51% x 26% = 13%`
- Probability: `[straight = 49%, l = 51%]`, conditional probability is `49% x 51% = 25%`

Using the metric of conditional probability, the Greedy algorithm choose a poor prediction **and** produced a contradictory result to the Probability algorithm. In reality, the model had equal confidence in every leaf class, but since there are *fewer* `straight` classes than `round` classes, the Probability algorithm prefers members of the `straight` class mechanically.

## How Did We Get Here

I opted to test the `LCPNModel` *prior* to training it. For almost all of my test cases, e.g. "Do conditional probabilities of leaves sum to 1.0?", I was getting the expected results. The only failing test: "Do the Greedy and Probability algorithms agree?". By doing this test before training the model, I replicated the case where the model classifiers (being untrained) were completely ambivalent about every child class, resulting in the Probability algorithm *always* choosing the path with the fewest classes.

Additionally, I had the the bad luck to try setting a seed via `set_seed(123)` in between runs which **fixed** the contradiction between the Greedy and Probability predictions by chance, sending me down a rabbit-hole of the non-deterministic aspects of `pytorch`.