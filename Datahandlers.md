Datahandlers are the underlying code responsible for loading data into memory, Canonada offers multiple types of datahandlers for different data formats. Also, Canonada offers the possibility to define custom datahandlers. The following page is divided into two different sections, the first one, lists the available datahandlers and their specific configuration fields and the second explains how to define custom datahandlers.

## Available built-in datahandler
All datahandlers have some common fields when configuring them in the catalog file. The following fields are common to all datahandlers:

- `type`: The type of datahandler to be used. A string that identifies the datahandler, e.g., `canonada.csv_rows`. All built-in datahandlers are prefixed with `canonada`.
- `keys`: A list of keys used when joining multiple sources in the same pipeline. If only one source is used in the pipeline, this field can be left as an empty list.

> Other fields are specific to each datahandler and are specified in the particular section of each datahandler.

### `canonada.csv_rows`
The `csv_rows` datahandler is used to save and load data from a single csv file row by row.

#### Specific configuration fields
- `headers`: An **optional** list of strings that represent the headers of the csv file. This feature can be specially useful when saving to a csv file that is not guaranteed to exist.
- `path`: A string that represents the path to the csv file.

Example entry for the catalog file:

```toml
[example]
type = "canonada.csv_rows"
keys = [] # Keys are only used when two sources from the catalog are ingested in the same pipeline
headers = ["id", "maximum", "mean"]
path = "data/stats.csv"
```

#### Expected formats
When **loading** data, `canonada.csv_rows` will return the csv file row-by-row in a dictionary format; where the keys of the dictionary are the headers of the csv file.

When **saving** data, `canonada.csv_rows` expects the data to be a dictionary where the keys are the headers of the csv file. Make sure that the keys of the dictionary match the headers of the csv file.

### `canonada.json_multi`
The `json_multi` datahandler is used to save and load data from multiple json files, ingesting or saving one file at a time.

#### Specific configuration fields
- `path`: A string that represents the path to the directory containing the json files.

Example entry for the catalog file:

```toml
[example]
type = "canonada.json_multi"
keys = []
path = "data/offset_signals"
```

#### Expected formats
When **loading** data, `canonada.json_multi` will return the content of each json file as a dictionary.

When **saving** data, `canonada.json_multi` expects the data to be a dictionary and **optionally** has a special format to name the resulting file, otherwise the dictionary will be saved as a json file with a random and unique name. To opt in for the special format, the dictionary must have two keys: `filename` (str) and `data` (dict). The `filename` key will be used as the name of the file while the `data` key will be dumped as the content of the file.

## Defining custom datahandlers

In some instances, the built-in datahandlers may not be enough for your needs. Canonada offers the possibility to define custom datahandlers by creating a *class* that inherits `Datahandler` and implements the necessary methods.

### Required Methods

A datahandler must implement at least the following methods:

- **`__init__(self, name: str, keys: list, **kwargs)`**: Initialize the datahandler with its name, keys for joining operations, and additional configuration parameters from the catalog

- **Either `_load(self, file: str)` or both `__getitem__(self, idx)` and `__iter__(self)`**:
  - **`_load(self, file: str)`**: A method to load data for a specific file identifier. This method is called lazily when data is accessed, making it efficient for working with multiple files. The `file` parameter corresponds to an item from `self.index`. When `_load()` is implemented, you populate `self.index` with file identifiers, and Canonada will call `_load(file)` on-demand as data is accessed during iteration.
  - **`__getitem__(self, idx)` and `__iter__(self)`**: Alternatively, you can implement these two methods together to define fully custom item access and iteration behavior. This approach gives you complete control over how data is accessed and iterated, allowing you to bypass the `self.index` and `_load()` mechanism entirely.

- **`save(self, **kwargs)`**: A method to save data passed as keyword arguments to the datahandler's destination

### Choosing Between `_load()` vs `__getitem__()` + `__iter__()`

The choice between implementing `_load()` or the pair `__getitem__()` + `__iter__()` depends on your use case:

**Use `_load()` when:**
- You're working with multiple files that should be loaded lazily
- You want to leverage Canonada's built-in lazy loading mechanism
- You can enumerate all data items upfront (stored in `self.index`)
- You want a simple, declarative approach where you specify what's available and how to load each item

**Use `__getitem__()` + `__iter__()` when:**
- You need completely custom iteration logic beyond file-based lazy loading
- You want to implement complex access patterns (e.g., slicing, filtered iteration, nested structures)
- You need dynamic iteration where available items cannot be enumerated upfront
- You want full control over the iteration state and behavior

### Understanding `self.index` and Lazy Loading with `_load()`

When using `_load()`, the workflow is:

1. In `__init__()`, you populate `self.index` with identifiers (e.g., file paths, file names, or keys)
2. During iteration, Canonada uses `self.index` to know what items are available
3. For each item, Canonada calls `_load(file)` lazily, only when that item is actually accessed
4. This approach enables efficient memory usage when working with multiple files, as only one file is loaded at a time

When using `__getitem__()` and `__iter__()`, you have full flexibility in how (or if) you use `self.index`, and you control the entire data access and iteration logic yourself.

### Additional Customization

Optionally, a datahandler can implement other methods to better suit the needs of the project. Refer to the datahandler implementations in the Canonada [source code](https://github.com/RLado/Canonada/blob/master/src/canonada/catalog/_datahandlers.py) for examples.

### Registration

**Additionally**, the custom datahandler **must** be registered in the `__init__.py` file of the `datahandlers` directory, adding to the `available_datahandlers` dictionary already defined.

Example:
```python
available_datahandlers.update({"custom_datahandler": CustomDatahandlerClass})
```

After defining the custom datahandler, it can be used in the catalog file as any other built-in datahandler. Just remember to include .datahandlers in the custom pipelines that make use of them.