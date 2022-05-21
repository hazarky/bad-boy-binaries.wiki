# Fun Fact: there are seven different ways of calling another program in C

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
## Sources
- https://www.mkssoftware.com/docs/man3/execl.3.asp