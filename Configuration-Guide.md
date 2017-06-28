In this guide, you will know how to customize IntPTI by hacking the configuration files.

***

IntPTI has 3-level configuration system. Details are listed as follows:
* **Top configuration** specifies the file for phase configuration, the scheduling type, error report type, function adapter class, library function alias and stop functions.
* **Phase configuration** specifies (1) which phases are to be used, (2) configurations for each phase and (3) the dependency relations over phases.
* **Analyze configuration** specifies options for static analysis algorithm.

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