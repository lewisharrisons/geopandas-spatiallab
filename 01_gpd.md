# Geopandas Course | Matt Forrest --SpatialLab


```python



import geopandas as gpd 
import pandas as pd  
```

```python
#Create dataframe, the following is a dictionary
#Dicts use key value pairs, Name with values(As a list)
#By indexing the list, you can access a single value from the key


data = {
    "Name": ["New York City","Sao Paulo","Tokyo","Lagos","Sydney"],
    "Population": [8419600,12325232,13929286,15000000,5312163],
    "Latitude": [40.7128,-23.5505,35.6895,6.5244,-33.8688]

}



citiesdf = pd.DataFrame(data)
```

```python 
print(citiesdf)
```
