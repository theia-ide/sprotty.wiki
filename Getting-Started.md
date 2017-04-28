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
    status: string = ''
}
```

The TaskNodeSchema is used to feed model contents into the Sprotty application, while the TaskNode represents the elements inside the application. Then you need to adapt the model factory so it knows when to create instances of TaskNode:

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
A view maps a model element to its graphical representation. In the following example we use the [JSX](https://www.typescriptlang.org/docs/handbook/jsx.html) syntax to create an SVG group with a `circle` and a `text` element. Here we reuse the pre-defined CircularNodeView, which takes care of computing edge anchors assuming a circular shape.

```typescript
export class TaskNodeView extends CircularNodeView {
    render(node: TaskNode, context: RenderingContext): VNode {
        const radius = this.getRadius(node)
        return <g key={node.id} id={node.id} >
            <circle class-task={true}
                    class-running={node.status == 'running'}
                    class-finished={node.status == 'finished'}
                    r={radius} cx={radius} cy={radius}></circle>
            <text x={radius} y={radius + 5} class-text={true}>{node.name}</text>
        </g>
    }

    protected getRadius(node: TaskNode) {
        return 20
    }
}
```

The SVG elements are styled with CSS:

```css
.task {
    fill: #c0e0fc;
    stroke: #444;
    stroke-width: 1;
}

.running {
    fill: #f00;
}

.finished {
    fill: #0f0;
}

.text {
    stroke-width: 0;
    stroke: #000;
    fill: #000;
    font-family: sans-serif;
    font-size: 11pt;
    text-anchor: middle;
}
```

## Configure your Application
TODO

## Connect the Model Source
TODO