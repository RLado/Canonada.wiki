Using notebooks with Canonada is a great way to explore and test your data pipelines. You can create a new notebook in the `notebooks/` directory of your project and import your catalog, pipelines, and systems to start working interactively with your data.

To import any catalog feature you can use the `catalog` module from Canonada. 
> Check [catalog documentation](Catalog.md) for more information.

Example:
```python
import canonada.catalog as catalog

# List all available catalog sources
print("Catalog sources:")
print(catalog.ls())
```

Of course, you can also import your **pipelines** and **systems** objects and use their `run` (or `run_once`) methods to explore your data without breaking your project structure.

Example:
```python
# Load a single data point from the datahandler
signal_dict = raw_signals_datahandler["signal_0"]

# Run the pipeline with the data point
pipeline_output = example__pipe.run_once({"raw_signals": signal_dict, "params:section_1.offset": 6})

print("Pipeline output:")
print("Output keys: ", pipeline_output.keys())
print(pipeline_output["stats"])
```

---

Check the [example notebook](https://github.com/RLado/canonada-simple-example/blob/master/notebooks/example.ipynb) that showcases some of the basic features of Canonada in a Jupyter notebook.
