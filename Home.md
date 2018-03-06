![PaperMachete Banner](https://raw.githubusercontent.com/wiki/cetfor/PaperMachete/banner.png)
# Thanks for checking out Paper Machete!
Paper Machete (PM) orchestrates Binary Ninja and GRAKN.AI to perform static analysis on binary targets with the goal of finding exploitable vulnerabilities. PM leverages the Binary Ninja MLIL SSA to extract semantic meaning about individual instructions, operations, register/variable state, and overall control flow. This data is then migrated into GRAKN.AI, a hyper-relational database. We then run queries against the database that are designed to look for indications of common software vulnerability classes.

## DARPA CGC Challenge Binary Pre-Analyzed Dataset
I'm extremely excited to share our analyzed data from many of the [CGC challenge binaries](https://github.com/trailofbits/cb-multios). You can download pre-analyzed CGC CB data from our [Amazon S3 bucket](http://papermachete.s3.amazonaws.com/index.html)! This allows you to skip the analysis step and play with Paper Machete even if you don't have a Binary Ninja license. If you are interested in using our pre-analyzed data, you'll probably want our [compiled CGC binaries](http://papermachete.s3.amazonaws.com/CGCDataPack1/cgc_challenges.zip) (239 MB) too. Differences in Clang versions can skew addresses and cause discrepancies between the data set and CGC binaries you compiled yourself.

The files we've provided are minified to reduce size. If you'd like to explore these files in a more human readable "pretty printed" form, you can use a Python one-liner:
```
python -m json.tool <binary_min.json>
```

## Getting Started
The following pages are designed to get you up and running with PM.

[Setup](https://github.com/cetfor/PaperMachete/wiki/Setup) - Get up and running with PM from a fresh install of Ubuntu.

[Graql Crash Course](https://github.com/cetfor/PaperMachete/wiki/Graql-Crash-Course) - Learn how to ask Grakn questions about your data in this Graql query language crash course!

## Advance Features
**Writing CWE Queries** - Learn how to write your own CWE queries for Paper Machete! (coming soon)

**Need for Speed** - Learn how to scale PM for large compute clusters and take advantage of that horse power! (coming soon)

## Trouble Shooting
**Common Paper Machete Problems** - Learn how to understand and fix common issues when using PM. (coming soon)

**Common GRAKN.AI Problems** - Learn about the limitations and quirks of the GRAKN.AI stack and how to overcome them! (coming soon)