# Fun Fact: there are eight different ways of calling another program in C

Did you know that there are a total of seven different ways to calling another program in C. All of them are not the same and some have huge differences and use cases.
By far the most popular is execve.

The family of exec in C are:
- execve(const char *path, char *const argv[], char *const envp[]);
- execl(const char *path, const char *arg0, ..., const char *argn, (char *)0);
- execle(const char *path, const char *arg0, ..., const char *argn, (char *)0, char *const envp[]);
- execlpe(const char *file, const char *arg0, ..., const char *argn, (char *)0, char *const envp[]);
- execv(const char *path, char *const argv[]);
- execvp(const char *file, char *const argv[]);
- execvpe(const char *file, char *const argv[], char *const envp[]);

Another way to execute that is not the exec family is **system();**

Here is simplified idea of how they are different.
- execve replaces the current process with a new process, running the command you specified as its first argument.
- 
## Sources
- https://www.mkssoftware.com/docs/man3/execl.3.asp
- https://stackoverflow.com/questions/10068327/what-does-execve-do
- https://linuxhint.com/exec_linux_system_call_c/
