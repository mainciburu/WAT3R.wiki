## Introduction

WAT3R is a pipeline for the analysis of single cell data enriched for the variable regions of T Cell Receptor (TCR) sequences. It was originally created to analyze data from the TREK-seq protocol, but if offers the flexibility needed to apply it to other single cell TCR enrichment methods. 

## Installation

Installation is done via Docker. Thus, WAT3R runs in a closed docker container, which ensures reproducibility and also includes every requirement for the pipeline to function.
First, build a local docker image for WAT3R. This can be done in two ways. 

#### A) Pull the image from docker hub

A prebuilt image is availeable at [docker hub](https://hub.docker.com/r/mainciburu/wat3r/tags). To pull it to your local computer, use:

```
docker pull mainciburu/wat3r
```

#### B) Build the image from source

All the files needed to build the WAT3R image are available on [GitHub](https://github.com/mainciburu/WAT3R). To do so, first clone the GitHub repository to your local machine. Then, redirect your working directory to the top-level folder, where the *Dockerfile* is located. Finally, build the image by:

```
docker build -t mainciburu/wat3r .
```

Once you have a local image of WAT3R, start a new interactive container to run your analysis.

```
docker run -it \
	--name WAT3R \
	--mount 'type=bind,source=<source>,target=/workdir' \
	--workdir '/workdir' \
	mainciburu/wat3r \
	bash
```

The `--mount` argument will mount a local folder of your choice (substitute `<source>` by the path) into the container. 

## Preparing data

## Running WAT3R

