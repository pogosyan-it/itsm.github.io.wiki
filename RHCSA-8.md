RHEL RHCSA 8  - Избранные вопросы

1. Which of the following commands enables you to redirect standard output
as well as standard error to a file?
a. 1&2> file
**b. > file 2>&1**
c. >1&2 file
d. 1>2& file

2>&1                  Redirects STDERR to the same destination as STDOUT. Notice that <\br>
                      this has to be used in combination with normal output redirection, as <\br>
                      in ls whuhiu > errout 2>&1. <\br> 
< (same as 0<)        Redirects STDIN.<\br>