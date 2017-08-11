## Overview

This repository contains all code for the Guttman Lab SPRITE pipeline.

The steps of this pipeline are listed to the right. In short, they are

1. Identify barcodes in your sequenced reads.
2. Align these reads to your genome of interest.
3. Discard alignments that don't meet certain criteria.
4. Group alignments into clusters.
5. Create heatmaps from clusters.

## Installation

Simply clone this repository. The Java code has been packaged as a JAR file which seems to run without problem on Mac and Linux systems. The Python scripts can also be run as-is.

All of the code for step one is in the /java subdirectory. All of the code for steps three, four, and five is in the /python subdirectory.

### Java requirements

If you need to create a new JAR file rather than use the provided one, you'll need

* Java 8
* the [Apache Commons CLI](https://commons.apache.org/proper/commons-cli/) library
* our lab's [bio](https://github.com/GuttmanLab/bio/wiki/) library.

The bio library also uses the [htsjdk](https://samtools.github.io/htsjdk/) library for parsing BAM files. This workflow doesn't parse BAM files with Java/bio, but your IDE may display a lot of ugly warnings if htsjdk isn't on your build path.

### Python requirements

The Python scripts require

* Python 2 (not Python 3 compatible!)
* Pysam (tested with pysam v0.9.0)
* NumPy (tested with numpy v1.7.1
* An installation of [Hi-Corrector](http://zhoulab.usc.edu/Hi-Corrector/)