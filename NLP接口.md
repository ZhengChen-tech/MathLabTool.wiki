[目录](https://gitee.com/xxyjskx1987/MathLabTool/wikis/%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3)
* **mlt_auto_code:** 自然语言处理接口。  
***参数：***  
****data:**** 自然语言处理数据。  
***例：***
```
var ret = mlt_auto_code("你好。");
mlt_page_console_log(ret, '\n');
```  
* **mlt_AI_NLP_chat:** 打开对话框，提供回调获取文本，返回回复文本。  
***param:***  
****msg:**** 获取对话框文本。  
****file_dir:**** 默认文件存储路径。  
***return:*** 返回对话框回复。  
***ex:***
```
mlt_AI_NLP_chat(function (msg, file_dir) {
    mlt_page_console_log('file_dir:', file_dir, '\n');
    mlt_page_console_log('get_msg:', msg, '\n');
    var ret_msg = msg;
    mlt_page_console_log('ret_msg:', ret_msg, '\n');
    return ret_msg;
});
```  