## Setting up the interaction
SmileTrain interacts with the cluster in a few ways:

* It submits jobs.
* It checks on the status of individual jobs.
* It sources a bashrc to ensure that modules are loaded, etc.

## Putting files in the right places
When looking up Greengenes taxonomies, SmileTrain uses a pickled dictionary. The taxonomy files from Greengenes have a format

    229854  k__Bacteria; p__Proteobacteria; c__Gammaproteobacteria; o__Legionellales; f__Legionellaceae; g__Legionella; s__
    3761685 k__Bacteria; p__OD1; c__; o__; f__; g__; s__
    3825327 k__Archaea; p__Crenarchaeota; c__MHVG; o__; f__; g__; s__

You can make these into a pickled dictionary with `tools/setup_tools/pickle_taxonomies.py`.