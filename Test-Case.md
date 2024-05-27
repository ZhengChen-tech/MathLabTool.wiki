* **mlt_hp_ln_add:** High precision large number addition.  
***ex:***
```
/** 
 *  The internal separator is 4 bits
 */
var add1 = [];
var add2 = [];
var adds = [];

add1.push("987654321.123456789");
add2.push("123.987");
adds.push("987654445.110456789");

add1.push("123.987");
add2.push("123.987");
adds.push("247.974");

add1.push("4321.1234");
add2.push("987654321.123456789");
adds.push("987658642.246856789");

add1.push("87654321.12345678");
add2.push("4321.1234");
adds.push("87658642.24685678");

add1.push("123.987");
add2.push("4321");
adds.push("4444.987");

add1.push("123.987");
add2.push("0.1234");
adds.push("124.1104");

for(var i in adds){
    var res = mlt_hp_ln_add(add1[i], add2[i]);
    mlt_page_console_log(i, res === adds[i], '\n');
}
```  