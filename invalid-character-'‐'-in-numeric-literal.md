GO报这个错是JSON解析失败，原因是POST提交时不是JSON而是form-data；

经查日志发现FORM提交了2次，一次是FORM ACTION提交的，一次是AJAX提交的；

原因是AJAX提交时，处理过程中出错，没有运行到最后返回false阻断FORM提交
