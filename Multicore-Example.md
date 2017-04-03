This page contains recipes for working on the Multicore example of Sprotty.

## Adding Kernel Properties

### 1. Enhance the textual grammar

 * Open `MulticoreAllocation.xtext` in `io.typefox.sprotty.example.multicore`. The grammar format is described in the [Xtext documentation](https://www.eclipse.org/Xtext/documentation/301_grammarlanguage.html).
 * Add properties to the `Kernel` rule. Available property formats: INT, STRING, ID
 * Right-click the file or editor &rarr; Run As &rarr; Generate Xtext Artifacts
