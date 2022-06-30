RHEL RHCSA 8  - Избранные вопросы

1. Which of the following commands enables you to redirect standard output <br/>
as well as standard error to a file? <br/>
a. 1&2> file <br/>
**b. > file 2>&1** <br/>
c. >1&2 file  <br/>
d. 1>2& file  <br/>

<pre>
2>&1            Redirects STDERR to the same destination as STDOUT. Notice that
                this has to be used in combination with normal output redirection, as
                in ls whuhiu > errout 2>&1.
< (same as 0<)  Redirects STDIN.
</pre>


2. You are looking for a variable that is set in a Bash login shell for all users. <br/>
Which of the following files is the most   likely location where this variable <br/>
is set? (Choose two.) <br/>
**a. /etc/profile**    for all users <br/>
b. /etc/bashrc <br/>
**c. ~/.bash_profile** for current users (in Ubuntu  ~/.profile ) <br/>
d. ~/.bashrc <br/>

3. A user wants to remove her complete history. Which of the following <br/>
approaches would do that? <br/>
a. **Remove the ~/.bash_history file and type history -c**. <br/>
b. Type history -c. <br/>
c. Remove the ~/.bash_history file. <br/>
d. Type history -c and close the current shell <br/>

