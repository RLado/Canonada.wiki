A pipeline is a group of functions related by their inputs and outputs designed to transform data. In Canonada, pipelines are defined as Python objects that contain functions known as Nodes. At the same time, Nodes are also objects that wrap a callable along with their inputs and outputs.

Pipelines must be defined in any script placed inside the `pipelines` directory located in the root of the project. Their definition takes 3 arguments:
* **name** (str) : The name of the pipeline that will be used to call the pipeline from the command line interface. (This name must be unique)
* **node** (list[Node]): The list of nodes that compose the pipeline, which can be listed in any order; Canonada will evaluate the execution flow based on the inputs and outputs of the nodes.
* **description** (str, optional): An optional description of the pipeline.

**Under construction...**