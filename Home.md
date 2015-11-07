## Brainstorming

#### Develop R package
* Function to create photo density based on given data set and region, for example
```R
photomap(data, flag = TRUE, top = 50, left = -50, right = 50, bottom = -50)
```
* ```flag``` : whether or not to automatically fit all the photos to the map (if ```TRUE```, bounding box variables are not needed)
* Function to check data set for usability (check that all necessary columns exist) 