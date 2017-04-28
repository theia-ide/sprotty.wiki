The main steps to obtain a Sprotty diagram are the following:

 1. Define your model by creating subclasses of `SModelElement`.
 2. Define the SVG to generate for each type of model element by implementing views.
 3. Configure the diagram through dependency injection.
 4. Connect to a model source, either local or remote

## Define the Model
Sprotty comes with a set of model classes that you can reuse for your application, e.g. `SNode` and `SEdge` for graphs and `SChildElement` for other views. However, it is often necessary to add application-specific properties to model elements, so their graphical views can be parameterized. For example, the following code defines a schema interface and a model class:

```typescript
interface TaskNodeSchema extends SNodeSchema {
    name?: string
    status?: string
}

class TaskNode extends SNode {
    name: string = ''
    status?: string
}
```

The TaskNodeSchema is used to feed model contents into the Sprotty view, while the TaskNode represents the elements inside the view. Then you need to adapt the model factory so it knows when to create instances of TaskNode:

```typescript
class FlowModelFactory extends SGraphFactory {
    createElement(schema: SModelElementSchema, parent?: SParentElement): SChildElement {
        if (this.isTaskNodeSchema(schema))
            return this.initializeChild(new TaskNode(), schema, parent)
        else
            return super.createElement(schema, parent)
    }

    isTaskNodeSchema(schema: SModelElementSchema): schema is TaskNodeSchema {
        return getBasicType(schema) == 'task'
    }
}
```

## Define the View
TODO

## Configure your Application
TODO

## Connect the Model Source
TODO