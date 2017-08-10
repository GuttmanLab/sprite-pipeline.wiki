## Overview

This repository contains all code for the Guttman Lab SPRITE pipeline.

## Installation

Simply clone this repository. The Java code has been packaged as a JAR file which seems to run without problem on Mac and Linux systems. The Python scripts can also be run as-is.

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