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

_/src/driverapi/launcher/main.cpp.in_ - Main for the launcher of Diogenes. Calls SyncTesting with the parameters passed from the user to launch Diogenes. This file also has a secondary function for analysis to obtaine the symbols for binary addresses in the program. 

_/src/driverapi/launcher/SyncTesting.cpp.in_ - Controls the launch of the stages of Diogenes for synchronizations and data transfers.

_/src/driverapi/launcher/APICaptureInstrimentation.cpp_ - Wraps libcuda/libcudart functions and uses a plugin (specified via a file) to use for instrumentation. libgotcha is used for function wrapping and the functions specified in the plugin are called. Data transfer deduplication makes heavy use of this functionality. 

_/src/driverapi/launcher/BPatchBinary.cpp_ - Wraps dyninst binary patching functionality for use by Diogenes (not currently used)

_/src/driverapi/launcher/BinaryLocationIDMap.cpp_ - Keeps track of locations that were instrumented by Diogenes (used by Load/Store Instrumentation)

_/src/driverapi/launcher/CallTransformation.cpp_ - Not currently used (future functionality)

_/src/driverapi/launcher/Common.cpp.in_ - Common functions used by Diogenes (string manipulation, finding files in directories, etc).

_/src/driverapi/launcher/DebugInstrimentationTemp.cpp_ - Debug class for instrumentation (not typically used)

_/src/driverapi/launcher/DynOpsClass.cpp_ - Wrappers for common functionality we need for Diogenes such as finding all functions, finding all modules, finding a specific function, and dealing with the power preamble. 

_/src/driverapi/launcher/DyninstCallsite.cpp_ - Class that wraps a dyninst found callsite in the program. This is a helper class for replacing function calls/etc.

_/src/driverapi/launcher/DyninstFunction.cpp_ - Wraps the dyninst function class. This wrapper contains helper functions to insert load store instrumentation and entry/exit instrumentation into a function. 

_/src/driverapi/launcher/DyninstFunctionWraps.cpp_ - Wrappers for specific glibc functions that we do not want to perform load store analysis on (such as memcpy). Instead of performing load/store anlaysis on these functions, we use the parameters (such as source/dest address + size) to identify the data being touched. 

_/src/driverapi/launcher/DyninstProcess.cpp_ - Dyninst process wrapper class. This class controls the launch of the process and the continuation of it after instrumentation is complete.

_/src/driverapi/launcher/FixCudaFree.cpp_ - Not currently used, future functionality

_/src/driverapi/launcher/FixCudaProblems.cpp_ - Not currently used, future functionality.

_/src/driverapi/launcher/InstrimentationTracker.cpp_ - Tracks the instrumentation inserted into the application (primarily for debugging purposes).

_/src/driverapi/launcher/LoadStoreInst.cpp_ - Outdated (and non-used) load store instrumentation class.

_/src/driverapi/launcher/LoadStoreInstrimentation.cpp_ - Currently used class to insert load store instrumentation into the program. During this process we also insert exit/entry instrumentation into the functions known to perform a synchronization. We use entry/exit instrumentation primarily because stalkwalking out of modified code frames results in unusable results (no dwarf availible). 

_/src/driverapi/launcher/LocateCudaSynchronization.cpp_ - Class to locate the synchronization function in Diogenes. Right now this class hashes libcuda (using md5sum) and compares it to a list of known drivers (specified in SyncDriverVerisons.txt). In the next release of Diogenes that fixes a bunch of bugs, the identification of this function will be automated. 

_/src/driverapi/launcher/MemRecorder.cpp_ - Future functionality (not used).

_/src/driverapi/launcher/PerformanceModel.cpp_ - Old performance model work (performance model is currently contained in the python code in the analysis subdirectory), currently this class is used primarily for gathering line number/file name for a binary point in a program.

_/src/driverapi/launcher/ProcessControl.cpp_ - Controls the process being instrumented.
 
_/src/driverapi/launcher/ReadLoadStoreFiles.cpp_ - Reads the data outputed by the load/store analysis plugin that was inserted into the application.

_/src/driverapi/launcher/ReadStackKeys.cpp_ - Reads the stack keys generated by plugins inserted into the application.

_/src/driverapi/launcher/StackStorage.cpp_ - Helper class for handling stacks generated by various Diogenes plugins.
 
_/src/driverapi/launcher/StacktraceSynchronizations.cpp_ - Captures stacktracing information for synchronizations.

_/src/driverapi/launcher/SymbolLookup.cpp_ - Lookup dwarf symbols for a specific binary offset/function

_/src/driverapi/launcher/SyncTesting.cpp.in_ - Controls the launch of the stages of Diogenes for synchronizations and data transfers.

_/src/driverapi/launcher/TimeApplications.cpp_ - No longer used

_/src/driverapi/launcher/TimeFirstUse.cpp_ - Collects the time between the first use of data (identified by load store analysis) and the end of the synchronization. Used for generating an estimate of time saved. 

_/src/driverapi/launcher/TimerInstrimentation.cpp_ - Inserts timers into the program. 

_/src/driverapi/plugins_ - Contains instrumentation plugins that are injected directly into the profiled process address space. We favor first party (in profiled process) collection due to higher performance and limited need to pause the process after launch. 

_/src/driverapi/plugins/DriverAPITrace_ - Simple tracing mechanism for the driver API of cuda. This is used primarily for debug purposes.

_/src/driverapi/plugins/common_ - Common files (primarily first party stackwalker stack tracing) used by more than one plugin.

_/src/driverapi/plugins/cupti_ - No longer used plugin to pull CUPTI data. We dropped this functionality after we discovered that synchronizations are not reported correctly by CUPTI. 

_/src/driverapi/plugins/datasynctimer_ - Collects timing information on data transfer operations 

_/src/driverapi/plugins/datatransfer_ - Performs hash checking of data transfers to determine if they are duplicates. This function compares a hash of the data being transfered to past transfers. In addition, we also check if the destination contains the data we are transfering. 

_/src/driverapi/plugins/echo_ - Simple echo test for Diogenes (used for debugging)

_/src/driverapi/plugins/memmanager_ - Not used, future work.
				
_/src/driverapi/plugins/memrecorder_ - Not used, future work.

_/src/driverapi/plugins/stacktrace_ - General stack tracing plugin to collect stack tracing information.

_/src/driverapi/plugins/synchtool_ - Synchronization load/store analysis plugin.
		
_/src/driverapi/plugins/timecall_ - Generic time call plugin (times any call that is wrapped by it)

_/src/driverapi/plugins/timetofirstuse_ - Synchronization time to first use of data plugin.

_/src/driverapi/plugins/transfer_timeline_ - Generates a timeline of data transfers, including whether or not the transfer is a duplicate and what prior transfer contained the duplicate.


