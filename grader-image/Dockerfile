# Grading image for MTHSTAT 216 Classroom 50 autograders.
#
# Classroom 50 requires a PUBLIC image that provides bash, curl, gh, git and python3.
# Everything students' notebooks load must be pre-installed here so each grading run
# fits inside Classroom 50's 15-minute limit (and uses few GitHub Actions minutes).
#
# Built and pushed to ghcr.io by .github/workflows/build-grader-image.yml.

FROM rocker/tidyverse:4.5

# System tools Classroom 50's runner needs
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl git python3 gh \
 && rm -rf /var/lib/apt/lists/*

# R packages used by course notebooks and by the grader.
# rocker images install from Posit Package Manager binaries, so this is fast.
# Add packages for later assignments here, then rebuild.
RUN install2.r --error --skipinstalled \
      ottr testthat jsonlite \
      openintro

# Fail the build early if anything the grader needs is missing
RUN Rscript -e 'library(ottr); library(openintro); library(tidyverse)' \
 && gh --version && git --version && python3 --version
