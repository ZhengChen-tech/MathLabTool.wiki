Welcome to the MathLabTool API Reference!
* **mlt_page_console_log:** print log in MathLabTool's console.  
***ex:*** mlt_page_console_log('Hi Code!' + '\n');  
* **mlt_draw_graph:** draw graph in MathLabTool.  
***param:***  
****graph_type:**** 'graph'.  
****title:**** title.  
****width:**** width.  
****height:**** height.  
****graph_data:**** object.  
***ex:*** var data = {
	scale_max: 20,
	scale_min: 0,
	scale_num: 10,
	data: [
		{
			color: 'red',
			data: [2, 5, 17, 10, 4]
		},
		{
			color: 'blue',
			data: [12, 15, 7, 1, 14]
		}
	]
};  
mlt_draw_graph('graph', 'test', 500, 400, data);  