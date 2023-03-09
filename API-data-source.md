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