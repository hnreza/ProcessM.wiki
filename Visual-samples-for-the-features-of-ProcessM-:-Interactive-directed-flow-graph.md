In this page you can find some visual samples of features provided in the Interactive directed flow graph custom visual of ProcessM package. These images are related to the sample Power BI project that you can visit it on web from [here](https://app.powerbi.com/view?r=eyJrIjoiMzUyZDAyMmQtYjRjNC00YTYwLWFiOGQtMzVmZmNmYWYyMWFkIiwidCI6ImM0ZDAyZmZlLTRlYTctNDViZC1iYTcwLTg5OWM3NTVkOGNhYiIsImMiOjl9) and download its Power BI project(.pbix format) from [this page](https://github.com/hnreza/ProcessM/blob/master/ProcessM.pbix):

## 1. Using "Filtering field"
Here, resource attribute of loaded [sample event log](http://www.processmining.org/_media/tutorial/repairexample.zip) is used for "Filtering field" of graph:

![resource field as "Filtering field"](https://raw.githubusercontent.com/hnreza/ProcessM/master/Graph%20filtering%20based%20on%20resource.jpg)
## 2. Using "Activity selecting"
On the output visual graph, when your mouse entered in each activity node, the process model is filtered and only related activities with depth one are enabled and the depth two related activities become semi-transparent and others are faded:
![Activity selecting](https://raw.githubusercontent.com/hnreza/ProcessM/master/Activity%20selecting.jpg)
## 3. Using "Sub graph clustering"
On the output visual graph, you can summarize the process model graph by using this technique. By double clicking on the the activity node that you want to the rest of its related activities become clustered, the shape of clicked node changes to rectangle:
![Sub graph clustering](https://raw.githubusercontent.com/hnreza/ProcessM/master/Subgrapgh%20clustering.jpg)
