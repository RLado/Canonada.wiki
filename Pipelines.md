A pipeline is a group of functions related by their inputs and outputs designed to transform data. In Canonada, pipelines are defined as Python objects that contain functions known as Nodes. At the same time, Nodes are also objects that wrap a callable along with a representation of their inputs and outputs.

Pipelines must be defined in any script placed inside the `pipelines` directory located in the root of the project. Their definition takes 3 arguments:
- **name** (str) : The name of the pipeline that will be used to call the pipeline from the command line interface. (This name must be unique)
- **node** (list[Node]): The list of nodes that compose the pipeline, which can be listed in any order; Canonada will evaluate the execution flow based on the inputs and outputs of the nodes.
- **description** (str, optional): An optional description of the pipeline.
- **max_workers** (int, optional): The maximum number of workers to use. Defaults to None (uses all available cores).
- **multiprocessing** (bool, optional): Whether to use multiprocessing. Defaults to True.
- **error_tolerant** (bool, optional): If an error occurs inside the pipeline does not stop its execution. Defaults to True.

On the other hand, Nodes can be defined anywhere and be imported into the pipeline script. Nevertheless, it is recommended to define them inside the `Pipeline` instantiation to keep the code organized and easy to read.

Nodes take 5 arguments:
- **name** (str): The name of the node.
- **input** (list[str]): The list of input arguments to the node given as strings.
- **output** (list[str]): The list of output arguments to the node given as strings.
- **func** (callable): The function to be executed by the node.
- **description** (str, optional): A description of the node.

Inputs and outputs are strings that act as references to the data sources and sinks present in the [catalog](Catalog) or represent intermediate results of the pipeline when not declared. To access a data source or sink defined in the catalog the string must match the name given in the [catalog](Catalog); otherwise, the data will be saved in memory and passed to the next node that requires it. To access parameters, the special keyword `params:` must be prepended to the parameter name.

## Let's see an example

```python
from canonada.pipeline import Node, Pipeline

# Import the node functions from pipelines/nodes/example_nodes.py 
from .nodes import example_nodes

# Simple pipeline
streaming_pipe = Pipeline("streaming_pipe", [
        # Read each signal from the catalog and add an offset defined in the parameters
        Node(
            func=example_nodes.add_offset, 
            input=["raw_signals", "params:section_1.offset"],
            output=["offset_signals"],
            name="create_offsets",
            description="Adds parametrized offset to the signals"
            ),
        # Save the previous output to disk with a dummy module
        Node(
            func=lambda x: x, # Just pass the input to the output
            input=["offset_signals"],
            output=["offset_signals_catalog"],
            name="save_offsets",
            description="Saves the offset signals using the datahandler specified in the catalog"
        ),
        # Calculate the maximum value of each signal
        Node(
            func=example_nodes.get_signal_max,
            input=["offset_signals"],
            output=["max_values"],
            name="get_signal_max",
            description="Calculates the maximum value of the signals"
        ),
        # Calculate the mean value of each signal
        Node(
            func=example_nodes.calculate_mean,
            input=["offset_signals"],
            output=["mean_values"],
            name="calculate_mean",
            description="Calculates the mean value of the signals"
        ),
        # Save the stats of the signals in a CSV file
        Node(
            func=example_nodes.list_stats,
            input=["offset_signals", "max_values", "mean_values"],
            output=["stats"],
            name="list_stats",
            description="Returns the stats of the signals"
        )
    ],
    description="This pipeline reads signals from the catalog, adds an offset, calculates the maximum and mean values, and saves the stats to disk"
)
streaming_pipe.max_workers = 50 # You can optionally set the maximum number of workers running concurrently (by default uses as many workers as cores in the machine)
```
> The full example is available [here](https://github.com/RLado/canonada-simple-example).

To call this pipeline from the command line interface, you would run the following command:
```bash
canonada run pipelines streaming_pipe
```

## Pipeline methods
Despite that the most common way to interact with a pipeline is by running it from the command line interface, you can also interact with it programmatically. The `Pipeline` class has the following methods available:
- `run`: Runs the pipeline.
- `run_once`: Given a dictionary of `known_inputs`, runs the pipeline once with those inputs and returns all the outputs in a dictionary.

Additionally, it is worth mentioning that you may set the maximum number of workers running concurrently by setting the `max_workers` attribute of the pipeline object. By default, Canonada uses as many workers as cores in the machine, but sometimes it is useful to limit the number of workers to avoid memory issues, or to increase the number of workers when the pipeline is not CPU-bound.

## Pipeline exceptions
At times, when executing a `Pipeline` you might have the need to stop the execution of a particular item, understood as the unit of data given by your pipeline's sources (datahandlers). To that end, Canonada provides two options:

> Remember to import `canonada.exceptions`

- **SkipItem** (Exception): Stops execution of the current item in a Pipeline without logging any errors.

- **StopPipeline** (Exception): Stops pipeline or system execution when raised.