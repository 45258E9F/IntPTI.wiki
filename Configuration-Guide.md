In this guide, you will know how to customize IntPTI by hacking the configuration files.

***

IntPTI has 3-level configuration system. Details are listed as follows:
* **Top configuration** specifies the file for phase configuration, the scheduling type, error report type, function adapter class, library function alias and stop functions.
* **Phase configuration** specifies (1) which phases are to be used, (2) configurations for each phase and (3) the dependency relations over phases.
* **Analysis configuration** specifies options for static analysis algorithm.

In the following we introduce each level of configuration in detail.

### Top Configuration

The following snippet shows an example top configuration file.

    phase.manager.config = /path/to/top.config
    phase.manager.executionType = SEQUENTIAL

    statistics.kind = HIERARCHICAL
    error.export.mode = LOG

    function.adapters = RangeFunctionAdapter, Pointer2FunctionAdapter
    function.RangeFunctionAdapter = map/alias.map
    function.stopFunctions = exit, abort, error, error_at_line

`phase.manager.config` specifies the location of phase configuration file. 

`phase.manager.executionType` specifies the scheduling type for phases, and there are two legal values: `SEQUENTIAL` and `PARALLEL` for sequential/parallel scheduling, respectively. 

`statistics.kind` refers to the kind of statistics for IntPTI and you can choose one from `CLASSICAL` and `HIERARCHICAL` while the latter is used in multi-entry analysis. 

`error.export.mode` specifies how to export error reports when IntPTI works as an ordinary static analyzer and its legal value includes `LOG` and `XML`.

`function.adapters` includes function adapters in use. Here a *function adapter* is a module that implements the semantics of library functions under specific abstract domains. 

`function.RangeFunctionAdapter` specifies the function name alias mapping used for the function adapter under range abstract domain (i.e. `RangeFunctionAdapter`). For example, `sin` and `sinf` are alias and thus their implemented semantics are identical.

`function.stopFunctions` specifies stop functions which trap the program such as `exit()`.

### Phase Configuration

IntPTI has a phase system which schedules static analysis tasks (including program repair tasks). The following snippet shows an example phase configuration.

    .SET
    DIR = org.sosy_lab.cpachecker.core.phase;
    .TES

    .DEF cfa
    .TYPE = $(DIR).CFACreatePhase
    parser.dialect = GNUC
    # parser.readLineDirectives = true
    # for real-world projects, the following flag should be set to false
    analysis.functionPointerCalls = false
    analysis.aggressivelyRemoveGlobals = true
    analysis.summaryEdges = true
    analysis.machineModel = LINUX64
    .FED

    .DEF summary
    .TYPE = $(DIR).SummaryComputationPhase
    base = /home/cxcfan/dev/IntPTI/config/fix_top/
    summaries = access.properties, range.properties
    summary.usedExternalSummary = ACCESS_SUMMARY, RANGE_SUMMARY
    summary.usedInternalSummary = ACCESS_LOOP_INTERNAL, RANGE_LOOP_INTERNAL
    .FED

    .DEF basic
    .TYPE = $(DIR).BasicAnalysisPhase
    phase.analysis.type = PROGRAM_REPAIR
    phase.repair.analysis = /home/cxcfan/dev/IntPTI/config/fix_top/rangeAnalysis.properties
    phase.repair.stopAfterError = false
    phase.repair.category = INTEGER
    # open the interactive mode
    phase.repair.interactive = true
    # for large code base, we should shutdown ARG export
    cpa.arg.export = false
    # for program repair, we should shutdown errorPath export
    cpa.arg.errorPath.export = false
    checker.weaknessForCheck = INTEGER_OVERFLOW, INTEGER_CONVERSION
    checker.range.conversion.refine = true
    checker.range.overflow.refine = false	
    .FED

    .RUN
    summary : cfa;
    basic : summary;

A phase configuration has three segments. The `DIR` segment defines the prefix for phase classes, and users should keep its default value. The `DEF` segments define phases and its format is as follows.

    .DEF [phase name]
    .TYPE = $(DIR).[phase class name]
    [configs]
    .FED

Here, `[phase name]` is the identifier for the phase in the configuration. A typical phase configuration for multi-entry analysis (which is also used in program repair) has three phases defined: `CFACreatePhase` for building control-flow automaton (CFA), `SummaryComputationPhase` for computing summaries and `BasicAnalysisPhase` which is a wrapper for common static analysis or program repair task.

In `CFACreatePhase`, `parser.dialect` specifies the C dialect to be supported. `analysis.functionPointerCalls` specifies whether function pointer calls are analyzed precisely. `analysis.aggressivelyRemoveGlobals` refers to whether the functions that are unreachable from the main function are removed. `analysis.machineModel` refers to the data model used for analysis. Its legal value includes `LINUX32` and `LINUX64` and they correspond to LP32 and LP64 data models, respectively.

In `SummaryComputationPhase`, `base` is the root location for summary configurations. `summaries` specifies summary configurations for use. `summary.usedExternalSummary` and `summary.usedInternalSummary` specify the summaries and invariants to be used in analysis, respectively. Here *summary* includes summaries for functions and loops while *invariant* refers to loop invariant. 

In `BasicAnalysisPhase`, `phase.analysis.type` specifies the type of analysis task and it can be `SINGLE` (legacy single entry analysis), `MULTI_ENTRY` (multi-entry analysis) and `PROGRAM_REPAIR` (automatic defect repair). In the following we explain options for `PROGRAM_REPAIR` type. `phase.repair.analysis` specifies the analysis configuration file. `phase.repair.category` specifies the target kind of defect to be repaired. `phase.repair.interactive` specifies whether the repair task is interactive. Users should let this option be `true` in order to use web interface for reviewing and managing the generated fixes. `cpa.arg.export` and `cpa.arg.errorPath.export` refer whether the ARG and the error paths are rendered as `.DOT` files, respectively. `checker.weaknessForCheck` specifies which kinds of defects should be checked. This is necessary for program repair because our repair approach is based on the static analysis result of specific kinds of program defects.

Finally, the `.RUN` segment defines the dependencies over phases. Its format is as follows:

    .RUN
    [phase] : [phase][,[phase]]*;
    ...
    
Each line of `[phase] : [phase]*;` specifies the phase dependencies. For example, `P1 : P2,P3;` denotes that `P1` depends on `P2` and `P3`, thus `P2` and `P3` must be precedent to `P1`.

### Analysis configuration

Analysis configuration defines options for configuring static analysis algorithm. It has the same format as the configuration file for CPAchecker. The available options and their legal values can be referred in `/path/to/IntPTI/doc/ConfigurationOptions.txt`.