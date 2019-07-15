# The PHPGraphics Wiki\
## The PHPGraphics is a class that can be used to make charts.\
example:\
_**$data=array('Xu Yanan'=>array('mon'=>827,'tue'=>2005,'wed'=>2660,'thu'=>520,'fri'=>1666),\
            'Test A'=>array('mon'=>1666,'tue'=>2345,'wed'=>2827,'thu'=>1314,'fri'=>99),\
            'Test B'=>array('mon'=>1827,'tue'=>1679,'wed'=>999,'thu'=>2520,'fri'=>1440),\
            '20050827'=>array('mon'=>527,'tue'=>2587,'wed'=>2018,'thu'=>1840,'fri'=>1234));\
$g->barChart($data,25, 20, 400,300);**_\
After running,the class will make a bar chart.\
**_$g->lineChart($data,25, 20, 400,300);_**\
If you give $data a value like the first example,you'll get a line chart;\
_**$g->pieChart(array('mon'=>827,'tue'=>2019,'wed'=>2660,'thu'=>520,'fri'=>1666),0,0,400,300);**_\
And the code can return you a pie chart if your code used the class; 