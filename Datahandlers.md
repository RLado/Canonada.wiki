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
In some instances, the built-in datahandlers may not be enough for your needs. Canonada offers the possibility to define custom datahandlers by creating a *class* that inherits from the `Datahandler` class and implements the necessary methods.

A datahandler must implement at least the following methods:
- **\_\_init__(self, name: str, keys: list, kwargs: dict)**
- **_load(self, file: str)**: A method to load data into the datahandler `self.index`
- **save(self, kwargs: dict)**: A method to save data passed as `kwargs` (keyword arguments) to the datahandler

Optionally, a datahandler can implement other methods to better suit the needs of the project. Refer to the datahandler implementations in the Canonada [source code](https://github.com/RLado/Canonada/blob/master/src/canonada/catalog/_datahandlers.py) for examples.

**Additionally**, the custom datahandler **must** be registered in the `\_\_init__.py` file of the `datahandlers` directory, adding to the `available_datahandlers` dictionary already defined. 

Example:
```python
available_datahandlers.update({"custom_datahandler": CustomDatahandlerClass})
```

After defining the custom datahandler, it can be used in the catalog file as any other built-in datahandler.
