The **catalog** is an abstraction that contains all the data **sources** and data **sinks** that can be used to build pipelines. It is defined in the `catalog.toml` file in the `config/` directory, centralizing the control of data sources and sinks. Moreover, the catalog module also is responsible for keeping and centralizing both parameters and credentials in their own files also located in the `config/` directory.

## Defining a catalog entry
The catalog file found at `config/catalog.toml` contains one section per data source or sink. Entries can have different fields depending on the type of [datahandler](Datahandlers) they use but they follow these general form:
```toml
[catalog_entry_name] # Used as a reference when declaring a pipeline
type = "data_handler_type" # The type of data handler
keys = ["key1", "key2"] # The keys used to join multiple sources in the same pipeline may be left empty (keys = [])
other_datahandler_specific_fields = ...
```

Datahandlers are the underlaying code responsible for loading data into memory and Canonada offers multiple types of handlers for different data formats.  The list of available datahandlers can be found in the [Datahandlers](Datahandlers) section, along with their specific configuration fields.

## Example definition of a catalog file
The following example is taken from [a simple example project](https://github.com/RLado/canonada-simple-example) and defines both data sources and sinks for the project, enabling loading and saving form **csv** and **json** files.

```toml
[raw_signals]
type = "canonada.json_multi"
keys = []
path = "data/raw_signals"

[stats]
type = "canonada.csv_rows"
keys = ["id"] # Keys are only used when two sources from the catalog are ingested in the same pipeline (leave an empty list otherwise)
headers = ["id", "maximum", "mean"]
path = "data/stats.csv"

[offset_signals_catalog]
type = "canonada.json_multi"
keys = ["id"]
path = "data/offset_signals"

[better_stats]
type = "canonada.csv_rows"
keys = []
headers = ["id", "length", "resolution", "mean", "maximum"]
path = "data/better_stats.csv"
```
> To see the full code for this example click [here](https://github.com/RLado/canonada-simple-example).

## Defining parameters and credentials
Similarly, parameters and credentials are defined in their own files in the `config/` directory. The parameters file is a TOML file that contains the parameters used in the pipelines, while the credentials file is a TOML file that contains the credentials used to access external services.

If you want to avoid commiting secrets to your repositories, you may want to use environment variables. Simply declare an environment variable with the same name as the flattened dummy entry in your `credentials.toml` and Canonada will override its value, changing `.` for `_`.

### Example definition of a parameters file
```toml
top_level_parameter = "value"

[section_1] # Arbitrary section name
offset = 5

[signal_processing]
threshold = 0.5
gain = 2.0
```

### Example definition of a credentials file
```toml
[AWS]
ACCESS_KEY = "your_access_key"
SECRET_KEY = "your_secret_key"
```
If you have a `credentials.toml` file exactly as above and an environment variable called `AWS_SECRET_KEY = "foo"` then when you invoke `catralog.credentials()["AWS.SECRET_KEY"]` you would get `"foo"` not `"your_secret_key"`. `catralog.credentials()["AWS.ACCESS_KEY"]`, on the other hand, would still return `"your_access_key"` as long as no environment variable called `AWS_ACCESS_KEY` is defined.

Be aware that if you define any entry with a "." (as in `SECRET.KEY = foo`), the corresponding environment variable should have "_" in place of any "." (for the provided example, it would be `SECRET_KEY` still). That means that if two entries are defined with the same name except one has "." and the other has "\_" (`SECRET_KEY = foo` and `SECRET.KEY = bar` for example), then both will be overriden by exactly the same environment variable (`SECRET_KEY=foobar` would set both variables to `foobar`).

## Accessing the catalog
There are two ways to access the catalog in Canonada:
1. **By defining a pipeline Node**: When defining a pipeline `Node`, any name declared in the catalog can be accessed by name in both the `input` and `output` fields.

For example:
```python
# Read each signal from the catalog and add an offset defined in the parameters
Node(
    func=example_nodes.add_offset, 
    input=["raw_signals", "params:section_1.offset"], 
    output=["offset_signals"], 
    name="create_offsets",
    description="Adds parametrized offset to the signals"
    ),
```
> In this example, `raw_signals` has been declared in the catalog and is used as an input. Note that the catalog parameters are accessed using the `params:` prefix.

2. **By using the `catalog` module**: The `catalog` module provides methods to list and access the catalog entries. The following methods are available:

- **ls() -> list:**
```
List all available datasets in the catalog.

Returns:
    list: A list of available datasets.
```

- **get(dataset_name: str) -> Datahandler:**
```
Get a datahandler from the catalog by dataset name.

Args:
    dataset_name (str): The name of the dataset to get.

Returns:
    Any: The datahandler object.
```

- **params() -> dict[str, any]:**
```
Get parameters.

Returns:
    dict: A dictionary with the project's parameters.
```

- **credentials() -> dict[str, any]:**
```
Get credentials.

Returns:
    dict: A dictionary with the project's credentials.
```
