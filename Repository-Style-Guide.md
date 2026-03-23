## Introduction

Most styling decisions in this project are automatically enforced on commit via [pre-commit](https://pre-commit.com/). Python files are checked and re-formatted using [Ruff](https://docs.astral.sh/ruff/). This page outlines style decisions which are **not** already handled by Ruff. Note that this is an *opinionated* style-guide based on my personal preferences, so take this with a grain-of-salt.

### Demo Scripts

This repository contains `99_demos/` directories which provide, for instance, examples of training **Flat** and **Local Classifier per Parent Node (LCPN)** CNN image classifiers. Personally, I don't enjoy working with interactive notebooks (i.e. `.ipynb` files), so all demos are standalone Python (`.py`) scripts which can be run via `uv run path/99_demos/00_demo_script.py` and which print outputs to the terminal.

There are three main types `print()` statements included in these demos:
1. **Progress Updates:** Format these like `print("\nUpdate...")`, e.g. `print("\nTraining FlatModel...")`.
2. **Summary Sections:** Format these like `print(\nTITLE")`, e.g. `print("\nTRAINING RESULTS")`.
3. **Diagnostics/Statistics:** Format these normally (optionally with indentation), e.g. `print(f"Accuracy {acc}")` or `print(f"  Loss {loss})`.

### Imports

Script imports should be ordered into 3 sections:
- **Standard Library Imports:** Modules that come pre-installed with Python (e.g., os, sys, typing, json).
- **Related Third-Party Imports:** Modules installed via pip or other package managers (e.g., sklearn, pandas, requests).
- **Local Application/Library Specific Imports:** Modules that are part of your specific project (e.g., utils.py, models.py).

Within section, order imports alphabetically or by function (e.g. `torch` and `numpy` imports might go together).

For example:
```python
from pathlib import Path

from torch.utils.data import DataLoader
from torchvision import transforms

from cnn.config import Config
from cnn.data import ImageDataset
```

### Code Comments

In general, I err on the side of caution when it comes to comments. In particular, if I found a piece of code unintuitive or challenging to write, or a piece of code was riddled with bugs on my first attempt, I leave a verbose in-line comment (usually verbosity ends up proportional to difficulty). Likewise, interactions with external code (e.g. `torch`, `PIL`, etc.) which aren't understandable from the reading your code should be commented on. See the below examples:

```python
# predict_greedy_fast() will always return a leaf node prediction,
# however some input samples may be partially labeled (i.e. have
# no "leaf" class). These partially labelled samples are excluded
# from evaluation.
all_preds.extend(pred for (pred, leaf) in zip(preds, is_leaf) if leaf)
all_true.extend(true for (true, leaf) in zip(true, is_leaf) if leaf)
```

```python
# `.convert("L")` converts to greyscale, which is appropriate for Zooplankton:
# https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image.convert
image = Image.open(self.image_paths[index]).convert("L")
```

Additionally, I prefer to keep comments and code within 80 characters per line and separate sections in my scripts like so:

```python
# Section in sentence case -----------------------------------------------------

# User settings ----------------------------------------------------------------

# Load input images ------------------------------------------------------------

```

### Miscellaneous 

#### Constants and Setup

If the user has to specify any settings within a script, list these immediately under the imports section:

```python
from pathlib import Path

from torch.utils.data import DataLoader, Subset
from torchvision import datasets, transforms

from cnn.models.flat import FlatModel

# User settings ----------------------------------------------------------------

CONFIG_FILE = "demo_flat.toml"
MODEL_NAME = "demo_flat"
N_CLASSES = 62

```

Script constants should be in `UPPER_CASE`.

#### Configuration

Where possible, I prefer to keep configuration settings for model training in an external file (e.g. `.txt`, `.TOML`, `.json`) and not, for instance, within a `training.py` script. For example, this project defines class hierarchies using JSON:

```json
{
    "root": ["yes_zooplankton", "not_zooplankton"],
    "yes_zooplankton": ["cladocera", "rotifer", "copepoda"],
    "cladocera": ["bosmina", "daphnia"],
    "copepoda": ["nauplius", "cyclopoid", "harpacticoid", "calanoid"],
    "not_zooplankton": ["exoskeleton", "fiber", "plant_matter"]
}
```
