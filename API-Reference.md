Welcome to the MathLabTool API Reference!
* **mlt_page_console_log:** print log in MathLabTool's console.  
***ex:***
```
mlt_page_console_log('Hi Code!' + '\n');
```  
* **mlt_draw_graph:** draw graph in MathLabTool.  
***param:***  
****graph_type:**** 'graph': line chart, 'graph_radar': radar chart.  
****title:**** title.  
****width:**** width.  
****height:**** height.  
****graph_data:**** object.  
***ex:***
```
var data_radar = {
	scale_max: 20,
	scale_min: 0,
	scale_num: 5,
	data: [
		{
			color: 'red',
			data: [[0, 2], [45, 5], [90, 17], [135, 10], [180, 4], [225, 4], [270, 4], [315, 4]]
		},
		{
			color: 'blue',
			data: [[0, 12], [45, 15], [90, 7], [135, 1], [180, 14], [225, 14], [270, 14], [315, 14]]
		}
	]
};

mlt_draw_graph('graph_radar', 'test', 600, 500, data_radar);

var data_line = {
	scale_max_y: 80,
	scale_min_y: 0,
	scale_num_y: 10,
	scale_max_x: 90,
	scale_min_x: 10,
	scale_num_x: 10,
	data: [
		{
			color: 'red',
			data: [[10, 14], [17, 11], [22, 77], [44, 15], [55, 12]]
		},
		{
			color: 'blue',
			data: [[11, 22], [12, 55], [14, 17], [15, 10], [77, 44]]
		}
	]
};

mlt_draw_graph('graph', 'test1', 500, 400, data_line);
```  