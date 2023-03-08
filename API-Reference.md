Welcome to the MathLabTool API Reference!
* **mlt_page_console_log:** print log in MathLabTool's console.  
***ex:***
```
mlt_page_console_log('Hi Code!' + '\n');
mlt_page_console_log('Hi Code!', '\n');
```  
* **csv2array:** Convert csv files to arrays.  
***param:***  
****path:**** Path and file name.  
****data_begin_row:**** The data is collected from the first row.  
****data_index_col:**** What column data to collect, array type.  
****data_struct:**** 'col': the first dimension of the array is column data, 'raw': the first dimension of the array is row data.  
***ex:***
```
var csv_ret = csv2array("D:/test.csv", {
	data_begin_row: 1,
	data_index_col: [6, 13, 20, 27, 34],
	data_struct: 'col'
});
mlt_page_console_log(csv_ret, '\n');
```  
* **mlt_draw_graph:** draw graph in MathLabTool.  
***param:***  
****graph_type:**** 'graph': line chart, 'graph_radar': radar chart, 'graph_histogram': histogram, 'graph_formula': Draw a custom formula image, 'custom': Draw custom graphics (circle, line segment).  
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

var data_histogram = {
	scale_max_y: 10,
	scale_min_y: 0,
	scale_num_y: 10,
	scale_max_x: 90,
	scale_min_x: -10,
	scale_num_x: 10,
	data: [
		{
			color: 'blue',
			avg: 20,
			min: 8,
			max: 77,
			width: 10,
			data: [11, 22, 12, 55, 14, 17, 15, 8, 77, 20]
		}
	]
};

mlt_draw_graph('graph_histogram', 'test2', 500, 400, data_histogram);

var formula_func = function (x){
        var res = 2 * x * x;
	return res;
};
var data_formula = {
	scale_max_y: 20,
	scale_min_y: 0,
	scale_num_y: 10,
	scale_max_x: 10,
	scale_min_x: -10,
	scale_num_x: 10,
	data: [
		{
			color: 'blue',
			formula: "x * x",
			i_var: ['x']
		},
		{
			color: 'red',
			formula_code: formula_func,
			i_var: ['x']
		}
	]
};

mlt_draw_graph('graph_formula', 'test6', 500, 400, data_formula);

var data_custom = {
	scale_step_px: 30,
	grid: 0,
	data: [
		{
			shape: 1,
			color: 'red',
			data: [[1, 2, 3, 0]]
		},
		{
			shape: 2,
			color: 'blue',
			data: [[1, 2, -1, 2], [1, 2, 1, -2], [-1, 2, -1, -2], [1, -2, -1, -2]]
		}
	]
};

mlt_draw_graph('custom', 'test1', 600, 500, data_custom);
```  
* **mlt_m_set_zero:** Matrix clearing.  
***param:***  
****matrix:**** Matrix, array type to be zeroed out.  
***ex:***
```
var m = mlt_m_set_zero([[1, 2], [5, 12]]);
mlt_page_console_log(m, '\n');
```  
* **mlt_m_trans:** The matrix transpose.  
***param:***  
****matrix:**** Matrices that need to be transposed, array types.  
***ex:***
```
var m = mlt_m_trans([[1, 2, 3], [5, 12, 10]]);
mlt_page_console_log(m, '\n');
```  
* **mlt_m_dot:** Matrix multiplication.  
***param:***  
****matrix1:**** Matrix multiplier, array type.  
****matrix2:**** Matrix multiplier, array type.  
***ex:***
```
var m = mlt_m_dot([[1, 2, 3], [5, 12, 10]], [[1, 5], [2, 12], [3, 10]]);
mlt_page_console_log(m, '\n');
```  
* **mlt_m_inv_gauss:** The inverse matrix.  
***param:***  
****matrix:**** Matrix, array type that needs to be inverted.  
***ex:***
```
var m = mlt_m_inv_gauss([[1, 3], [2, 7]]);
mlt_page_console_log(m, '\n');
```  
* **mlt_m_set_one:** The identity matrix.  
***param:***  
****matrix:**** It needs to be set to the identity matrix, array type.  
***ex:***
```
var m = mlt_m_set_one([[1, 2], [5, 12]]);
mlt_page_console_log(m, '\n');
```  
* **mlt_get_norm_dist_box_muller:** Generate normally distributed data (box-muller).  
***param:***  
****num:**** Number of samples.  
****avg:**** Average value.  
****sr:**** Standard deviation.  
***ex:***
```
var nd = mlt_get_norm_dist_box_muller(500, 50, 20);
mlt_page_console_log(nd, '\n');
```  
* **mlt_get_average_sum_max_min:** Generate average, quantity, maximum and minimum values.  
***param:***  
****data:**** Data to be computed, array type.  
***ex:***
```
var ret = mlt_get_average_sum_max_min([1, 2, 3, 4]);
mlt_page_console_log(ret, '\n');
```  
* **mlt_get_var_sr:** Generate the variance and the standard deviation.  
***param:***  
****data:**** Data to be computed, array type.  
****avg:**** Average value of data.  
***ex:***
```
var var_sr = mlt_get_var_sr([1, 2, 3, 4], 2.5);
mlt_page_console_log(var_sr, '\n');
```  
* **mlt_kalman_filter:** Kalman filtering.  
***param:***  
****data:**** Collect data, array type.  
****Q:**** Q。  
****R:**** R。  
****init_P:**** Initialize the P value.  
****init_predict_data:**** Initialize the predicted value.  
***ex:***
```
var kf = mlt_kalman_filter([1, 2, 5, 6], 0.05, 0.08, 0, 0);
mlt_page_console_log(kf, '\n');
```  
* **mlt_calc_formula:** Calculate a custom formula.  
***param:***  
****formula:**** Custom formula.  
****i_var:**** Argument, array type.  
****i_var_val:**** Argument value, array type.  
***ex:***
```
var formula = "2 * x + (4 + x / 3 + (6 - 2 * 10 / 5) - 19) + 6 / x";
mlt_page_console_log(mlt_calc_formula(formula, ['x'], ['12']), '\n');
```  
* **mlt_draw_graph_dim3:** draw three-dimensional graph in MathLabTool.  
***param:***  
****graph_type:**** 'graph': line chart.  
****title:**** title.  
****width:**** width.  
****height:**** height.  
****graph_data:**** object.  
***ex:***
```
var data_line_3d = {
	scale_max_x: 20,
	scale_min_x: 0,
	scale_num_x: 5,
	scale_max_y: 20,
	scale_min_y: 0,
	scale_num_y: 5,
	scale_max_z: 20,
	scale_min_z: 0,
	scale_num_z: 5,
	data: [
		{
			color: 'yellow',
			data: [[1, 2, 3], [6, 19, 1], [4, 5, 20], [11, 5, 16], [18, 12, 13]]
		}
	]
};

mlt_draw_graph_dim3('graph', 'test6', 500, 400, data_line_3d);
```  