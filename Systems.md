Pipeline systems or simply **systems** are a construct to define the sequential execution of a series of pipelines. Systems are defined in a similar way to pipelines, but they are composed of **pipelines** instead of **nodes**, allowing the user to define complex workflows that will be executed sequentially.

Systems take 3 arguments:
- **name** (str): The name of the system that will be used to call the system from the command line interface. (This name must be unique)
- **pipelines** (list[Pipeline]): The list of pipelines that compose the system, which will be executed in the order given.
- **description** (str, optional): An optional description of the system.

All systems **must** be defined in a file(s) inside the `systems` directory of the project and can be invoked from the command line interface using the `canonada run systems <given_system_name>` command.

## Let's see an example

```python
from canonada.system import System

# Import the pipelines from pipelines/example_pipelines.py
import pipelines.example_pipelines as example_pipelines


# Define the pipeline system equivalent to `canonada run pipelines streaming_pipe calculate_better_stats`
example_system = System(
    name="example_system",
    pipelines=[
        example_pipelines.streaming_pipe, # Where `streaming_pipe` is a Pipeline object
        example_pipelines.calculate_better_stats, # Where `calculate_better_stats` is a Pipeline object
    ],
    description="This system runs the example pipelines sequentially. First `streaming_pipe` and then `calculate_better_stats`.",
)
```
> The full example is available [here](https://github.com/RLado/canonada-simple-example).

Now, the system can be executed from the command line interface using the following command:
```bash
canonada run systems example_system
```

## System methods
In terms of methods, systems are simpler than pipelines and only offer the `run` method, which executes the system and takes no arguments.
