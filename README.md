# SeuratDocker

This repository contains the source Dockerfiles for images with CRAN releases of Seurat.

As of tag `6.0.1` and pushes to `develop` and `latest` from Nov 30 2026, Seurat is built under R 4.6.2 under Ubuntu 26.04 LTS (Resolute Raccoon) with base image `rocker/r-ver:4.6.2` ([reference](https://rocker-project.org/images/versioned/rstudio.html), [source](https://github.com/rocker-org/rocker-versioned2)); Bioconductor is pinned to release 3.24.

_Note: the main Seurat image (`seurat/Dockerfile`) launches R by default. To open an interactive Bash shell instead, run `docker run --rm -it seurat bash`._