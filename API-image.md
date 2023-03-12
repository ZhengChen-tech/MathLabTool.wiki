[Contents](https://github.com/xxyjskx1987/MathLabTool/wiki/API-Reference)
* **mlt_handle_video:** Video processing.  
***param:***  
****name:**** Dialog name.  
****width:**** Dialog width.  
****height:**** Dialog height.  
****interval:**** Image acquisition interval.  
****callback:**** Processing image.  
***ex:***
```
mlt_handle_video('test1', 600, 400, 1000, function(data) {
	mlt_page_console_log(data);
});
```  
* **mlt_video_gray_avg:** The average value generates a grayscale image.  
***param:***  
****data:**** Pixel data.  
***ex:***
```
mlt_video_gray_avg(data);
```  