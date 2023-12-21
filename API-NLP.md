[Contents](https://github.com/xxyjskx1987/MathLabTool/wiki/API-Reference)
* **mlt_auto_code:** Natural Language Processing interface.  
***param:***  
****data:**** A paragraph of text.  
***ex:***
```
var ret = mlt_auto_code("How are you.");
mlt_page_console_log(ret, '\n');
```  
* **mlt_AI_NLP_chat:** Open the dialog box, provide a callback to get the text, and return the reply text.  
***param:***  
****msg:**** Dialog box text return.  
****file_dir:**** Default file storage path.  
***return:*** Return to the dialog box.  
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