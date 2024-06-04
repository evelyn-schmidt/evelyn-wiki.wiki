# Basic Commands I always F*ing forget
```python
obj = sc.read_h5ad("name.h5ad")
obj.obs # meta data
obj.obs.columns # column names of metdata
obj.obs["Donor"].value_counts() # basically R table
```

## Exporting metadata from scanpy object
```
obj.obs["Donor"] # specfic column of meta data
obj_df = pd.DataFrame(obj.obs) # create a panda dataframe of meta data
obj_df.to_csv("56546and9792_fulltimepoints_meta.csv", sep=',') # export meta data to scv
```
