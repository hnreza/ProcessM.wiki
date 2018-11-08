# BIpm: Key Combination of BI and Process Mining
This  R-powered custom visual generates the directed flow graph with an interactive path on the loaded data set. The output visual is interactive that means after the process model is created you can select, drag and move activity nodes easily. Some attractive features are visualized [here](https://github.com/hnreza/ProcessM/wiki/Visual-samples-for-the-features-of-BIpm:-Key-Combination-of-BI-and-Process-Mining).

## Dragging fields into the visual custom data field slot
The loaded data set in Power BI should have basic following attributes of the event log for process mining:
### 1. CaseId

This field is mandatory and according to the process mining literature, it is the unique value for all executed activities for one case, customer, product, offer, or etc. The data type of this field should be **numeric**.

### 2. Activity
This field is also mandatory and according to the process mining literature, it is related to the name of available activities participating in the process.

### 3. Timestamp
This field is also mandatory and according to the process mining literature, it records the execution time of a specific activity related to a specific case. The data type of this field can be numeric or timestamp. Notably, any ordering of integer value such series is also acceptable.
> Be careful! Typically, CaseId, Activity, and Timestamp should be set as "Don't summarize"![](https://raw.githubusercontent.com/hnreza/ProcessM/master/Dont%20summarize.jpg) in order to be considered as row-based granularity. 

### 4. Path threshold
This field is optional and sets the threshold determining how many paths among the activities in the output graph should be plotted. The format of this field is a percentage and should be within the range 1-100, the default value is 80%. The threshold works on the frequency of relation between two activities based on the unique values of case identifiers (Distinct count of CaseId). In order to avoid from disconnected output graph, even in the lowest value of this threshold, main paths remain. 

You can define a "what if the parameter" (New Parameter from Modeling tab in Power BI desktop) ranged 1-100 and change it to the single value to use the filtering slice scrolling. 

### 5. Activity threshold
This field is optional and sets the threshold determining how many activities in the output graph should be plotted. The format of this field is a percentage and should be within the range 1-100, the default value is 100%. The threshold works on the frequency of activities based on the unique values of case identifiers (Distinct count of CaseId).

You can define a "what if the parameter" (New Parameter from Modeling tab in Power BI desktop) ranged 1-100 and change it to the single value to use the filtering slice scrolling. 
