# ```POST kibana/createVisualization/:name```
* create a index pattern with name **name***

# `POST kibana/createSearch/:name`
* create a search table with name **name-search** from index pattern **name***

# `POST kibana/createVisualization/:name`
* create a visualization with name **name-visualization** from index pattern **name***

# `POST kibana/createDashboard/:name`
* create a dashboard with name **name-dashboard** containing **name-search** and  **name-visualization**

## Response
```json
{
   "success": True
}
```