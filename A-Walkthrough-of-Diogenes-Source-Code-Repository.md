# Background

This document is to serve as a walk-through of what function/role each folder/file contained within this repository performs.

## Diogenes Performance Data Collection Approach

Diogenes uses a mutli-stage/multi-run approach to binary data collection. For each stage of execution, Diogenes inserts instrumentation into the application to collect a portion of the performance data needed for its analysis. A description of the stages that exists in Diogenes, what performance data is gathered at each stage, and why these stages are separate can is available in the Diogenes SC [paper](https://dl.acm.org/citation.cfm?id=3356213). 

Diogenes primarily collects performance data by modifying the binary image of the application (and its associated libraries) when they are loaded at runtime. When an application is started, Diogenes loads a collection library into the applications address space (called a plugin). The applications binary image is then modified to call into this collection library when certain events take place (varies based on stage/plugin used). 

It is important to note that we do not use Nvidia's performance tool interface, CUPTI, for data collection. We collect performance data on CPU/GPU events via direct modification of the CUDA user space driver (libcuda.so). This allows Diogenes to collect performance data on synchronizations that are not reported by CUPTI (CUPTI, as of CUDA 10, generates synchronization timing information/records/callbacks for only ~4 calls in the entire API). Diogenes instruments the internal function inside of libcuda that performs the synchronization (specifically the function that waits for the synchronization to complete). This allows us to collect what API call was responsible for a synchronization and to time the wait that occurred. The identification of this function is required for Diogenes to run and in the very near future a technique to automate the identification of this function will be pushed out (removing the need for the user to magically supply the offset into libcuda of this function). 

## Source tree walkthrough

_/build_ - Empty directory typically used to build Diogenes.

_/experiments_ - Experiments performed with Diogenes (in progress and will be updated)

_/install_wrappers_ - Python installation wrappers (these are depricated and will be removed)

_/spack/cudadedup_ - Spack install file for Diogenes. The spack package for Diogenes needs to be updated to support new dependencies (and to have its name changed to Diogenes). 

_/src/analysis_ - Contains the analysis scripts used to generate the final output of Diogenes. 

_/src/analysis/Driver2.py_ - Python file used to read raw Diogenes files and output json intermediates for the various groupings of Data diogenes generates (as described in the SC paper). Running this file is required for any of the groupings to work.

_/src/analysis/SequentialDump.py_ - Builds the sequence grouping containing lists of sequential unnecessary operations.

_/src/analysis/BuildSinglePoint.py_ - Builds the single point grouping of unnecssary/misplaced operations. 

_/src/analysis/TemplateFolder.py_ - Builds the template folding grouping. This file will also display the results of Diogenes using a small command line based GUI. 

_/src/deduplicate_ - Depreicated features from experiments conducted a few years ago that will be removed in the near future.

_/src/driverapi_ - Main folder containing a vast majority of Diogenes itself. The files in the root of this directory contain the workings of the API wrapper. We are moving away from using this horrifically over-engineered wrapper but some of the older components of Diogenes itself rely on this being present. 

_/src/driverapi/defs_ - Function definitions for the CUDA API used to automatically generate the API wrapper.

_/src/driverapi/launcher_ - This folder contains a vast majority of the current work on Diogenes.