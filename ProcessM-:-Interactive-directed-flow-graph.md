Welcome to the ProcessM!

This package provides some Power BI custom visuals for doing process mining. Now, the first one is ready to use called "ProcessM : Interactive directed flow graph". Others will be released soon. 

This package facilitates the interesting tool for the application of [Multidimensional Process Mining](http://www.padsweb.rwth-aachen.de/wvdaalst/publications/p826.pdf) : Process Cubes. This means that you can discover, compare and analyze the process model of any cross filtered of your event log (dices and slices) and as a result design the improvement plan for your process or organization.

Download and use it, I hope you enjoy process mining with this simple tool via [Microsoft Power BI](https://powerbi.microsoft.com/en-us/).
***

# ProcessM : Interactive directed flow graph
This custom visual generates the directed flow graph with interactive path and activity filtering on the loaded data set. The output visual is interactive that means after the process model is created you can select, drag and move, cluster each of activity nodes of it. At the end of this page, these features are mentioned.

The loaded data set in Power BI should have basic following attributes of event log for process mining:
### 1. CaseId

This field is mandatory and according to the process mining literature, it is the unique value for all executed activities for one case, customer, product, offer, or etc. The data type of this field should be **numeric**.

### 2. Activity
This field is also mandatory and according to the process mining literature, it is related to the name of available activities participating in the process.

### 3. Timestamp
This field is also mandatory and according to the process mining literature, it records the execution time of a specific activity related to a specific case. The data type of this field can be numeric or timestamp. Notably, any ordering of integer value such series is also acceptable.

### 4. Filtering field
This field is optional. When this field is empty, one activity from the list of all activities in the top left side of the output visual can be chosen and then just the selected activity is enabled and the others become transparent. By filling this field by any other related attribute such as resource instead, the related activity/activities is is enabled and the others become transparent.

### 5. Path threshold
This field is optional and sets the threshold determining how many paths among the activities in the output graph should be plotted. The format of this field is percentage and should be within the range 1-100, the default value is 80%. The threshold works on the frequency of relation between two activities based on the unique values of case identifiers (Distinct count of CaseId). In order to avoid from disconnected output graph, even in the lowest value of this threshold, main paths remain. 

You can define a "what if parameter" (New Parameter from Modeling tab in Power BI desktop) ranged 1-100 and change it to single value to use the filtering slice scrolling. 

### 6. Activity threshold
This field is optional and sets the threshold determining how many activities in the output graph should be plotted. The format of this field is percentage and should be within the range 1-100, the default value is 100%. The threshold works on the frequency of activities based on the unique values of case identifiers (Distinct count of CaseId).

You can define a "what if parameter" (New Parameter from Modeling tab in Power BI desktop) ranged 1-100 and change it to single value to use the filtering slice scrolling. 
