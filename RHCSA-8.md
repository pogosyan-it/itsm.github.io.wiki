RHEL RHCSA 8  - Избранные вопросы

1. Which of the following commands enables you to redirect standard output <br/>
as well as standard error to a file? <br/>
a. 1&2> file <br/>
**b. > file 2>&1** <br/>
c. >1&2 file  <br/>
d. 1>2& file  <br/>

2>&1  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                Redirects STDERR to the same destination as STDOUT. Notice that <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                     this has to be used in combination with normal output redirection, as <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;                     in ls whuhiu > errout 2>&1. <br/> 
< (same as 0<)   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     Redirects STDIN.<br/>