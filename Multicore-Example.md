This page contains recipes for working on the Multicore example of Sprotty.

## Adding Kernel Properties

_Note:_ Currently the process of adding more information to be visualized involves quite a lot of steps. This might be improved in the future by including a code generator for the client and server data structures.

### 1. [Server] Enhance the textual grammar

 * Open `MulticoreAllocation.xtext` in `io.typefox.sprotty.example.multicore`. The grammar format is described in the [Xtext documentation](https://www.eclipse.org/Xtext/documentation/301_grammarlanguage.html).
 * Add properties to the `Kernel` rule. Available property formats: INT, STRING, ID
 * Right-click the file or editor &rarr; Run As &rarr; Generate Xtext Artifacts

### 2. [Server] Enhance the server-side model

 * Open `MulticoreProcessorModel.xtend` in `io.typefox.sprotty.example.multicore.web.diagram`.
 * Add properties to the `AllocatedTask` class.

### 3. [Server] Implement the text-to-model transformation

 * Open `MulticoreAllocationDiagramGenerator.xtend`in `io.typefox.sprotty.example.multicore.web.diagram`.
 * Add code to copy the properties from the `Kernel` instance (part of the textual AST) to the `AllocatedTask` instance in the `createAllocatedTask(..)` method.

### 4. [Client] Enhance the client-side model

 * Open `chipmodel.ts` in `examples/multicore/src`.
 * Add properties to the `AllocatedTask` interface.

### 5. [Client] Enhance the view component

 * Open `views.tsx` in `examples/multicore/src`.
 * Add visual representations of the added properties to the `CoreView` class using SVG.