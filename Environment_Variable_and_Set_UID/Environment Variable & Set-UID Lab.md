# Manipulating Environment Variables

## Using `printenv` or `env` command

### `printenv` command can be used to list all current linux Environment Variables or get the value of a specific EV, such as `printenv PWD`, whereas `env` can display them and run a programm in a modified environment.

![](screenshots2/printenv.png)

## Using `export` and `unset`

### `export` command is used to create an environment variable or to promote a local variable to an environment variable. In other words, this variable is accessible in all shells and not just the shell where it was created, such as in bash. `unset` command is used to delete a local or environment variable.

![](screenshots2/export.png) ![](screenshots2/unset.png)

# Passing Environment Variables from Parent Process to Child Process

## Compiling and Running the program

### we first compile the program using `gcc myprintenv.c` which will generate a binary call, that is, it converts human-readable language into machine-readable language. If the program doesn't throw any errors when you compile it, that means it's ready to run.

![](screenshots2/myprintenv.png)

### Once the program has been successfully compiled, we can run it and save the output to a file named "child.txt."

![](screenshots2/2.2-s1.png) 

### Now that we have the output from the child process, we'll modify the program to get the output from the parent process. We'll comment out `printenv()` in the child process and uncomment `printenv()` in the parent process to retrieve the environment variables. We compile it again, confirm it compiles correctly, and save the output once more to a file named "parent.txt." The output needs to be saved again because this time the program will execute `printenv()` in the original process—that is, the parent process.

![](screenshots2/nano.png) ![](screenshots2/2.2-s2.png) ![](screenshots2/changeprogram.png)

### Finally, we'll use the `diff` command to compare the output we got from the child process `child.txt` with the one from the parent process `parent.txt`. The command doesn't produce any output, which means both files are identical. This proves that the fork() system call created a new process called the "child process." This new process is an exact copy of the parent process's environment variables.

![](screenshots2/diff.png)

## Environment Variables and `execve()`

### Now we'll see how the `execve()` function works using the following program. The `execve()` function makes a system call that doesn't create a new process like `fork()` does; instead, it wipes the current process and replaces it with a new program, data, stack, and bss without changing the process ID—it remains the same process. 

![](screenshots2/myenv.png)

### When compiling and running the program, we can see that there is no output, the program did not print all the environment variables of the current process.

![](screenshots2/2.3-s1.png)

### Now we'll modify the program by replacing `NULL` with `environ`.

![](screenshots2/2.3-s2.png)

### When we recompile and run it, we can see that this time it does show all the environment variables of the current process. In conclusion, unlike `fork()` which automatically clones the environment, `execve()` must have the environment passed to it manually via the third parameter. If NULL is passed, the new program starts completely empty, which explains why we didn't get any output in the first call.

![](screenshots2/2.3-s2.1.png)

## Environment Variables and system()

### The `system()` function works in a much more user-friendly way than `execve()`. When `system()` is called, it takes a command as a parameter, enters the function, and automatically carries over all existing environment variables. It then clones the parent process using `fork()`, as seen previously. After that, it uses execl(), which calls `execve()`—a function that clears and replaces the child process's memory with `/bin/sh`. This process then becomes a shell and executes the command that was passed as a parameter.

![](screenshots2/system.png) ![](screenshots2/2.4.png)

## Environment Variables and Set-UID programs

### In this task, we'll see how a normal program can gain root or other user privileges through something called Set-UID. For this to work, you first have to change the file owner, usually to `root`, and then set the Set-UID permission bit using `chmod`, either with `chmod u+s` or by adding a 4 to the octal value `4755`.

### The following program will print the environment variables of the current process. But, before running it, we will export three environment variables: `PATH`, `LD_LIBRARY_PATH`, and `MY_VARIABLE`—the latter being a custom environment variable—and show whether the program, once executed, would inherit the environment variables from the parent process or not.

![](screenshots2/task5.png)

### When running the program, it inherited the exported environment variables `PATH` and `MY_VARIABLE`, but not the `LD_LIBRARY_PATH` environment variable.

![](screenshots2/2.5-s3.png) ![](screenshots2/2.5-s3.2.png)

## The PATH Environment Variable and Set-UID Programs

### In this task, we will exploit the vulnerability of the `system()` function when used within a Set-UID program owned by root. We will use the following program which calls the `system()` function, passing it only the relative path `ls` instead of the absolute path. This can be dangerous because a programmer can create a malicious program with the same name as the relative path. However, to demonstrate this, the shell must first be changed from Dash to zsh, since running it with Dash would prevent the vulnerability from being exploited.

![](screenshots2/2.6.png) ![](screenshots2/2.6-note.png) ![](screenshots2/2.6-s2.png)

### This is the malicious program that will run instead of `/bin/ls` and save the ouput in a file called `ls`. Also we must change the `PATH` environment variable so that it looks in the current directory before the system directories.

![](screenshots2/malicious.png) ![](screenshots2/2.6-s3.png)

### Now, when compiling the program with Set-UID permissions, we can see that the vulnerability was successfully exploited; the program ran the fake command instead of the real one.

![](screenshots2/:task6.png)

## The LD PRELOAD Environment Variable and Set-UID Programs

### The goal of this task is to investigate how the LD_PRELOAD environment variable affects the behavior of ld.so or ld-linux.so in normal programs and programs with Set-UID permissions.

### First, we'll look at how this environment variable behaves when run with a normal program. We'll build a dynamic link library using the following program, which overrides the `sleep()` function.

![](screenshots2/mylib.png)

### We compile it and export the environment variable using the fllowing commands

![](screenshots2/compilemylib.png)

### Now we compile the following program, which calls the `sleep()` function passing the number 1 as a parameter, allowing us to see which function is being used—the system's or our own.

![](screenshots2/myprog.png)

### When running it as a normal user, we can see that there was no pause in the program, meaning that it was our `sleep()` program that ran

![](screenshots2/myprog1.png)

### When running it again, this time with root privileges and Set-UID permissions, we can see that it did run the system's `sleep()` function, which paused for 1 second before executing the rest of the program. This is because the dynamic linker/loader has a security feature that determines that if a program is run with Set-UID permissions, it is not trustworthy, so it ignores all environment variables starting with LD_*.

![](screenshots2/myprog2.png)

### Now, when it runs as a Set-UID root program but from the root user, we see that it runs our `sleep()` function instead of the system's. This is because the loader detects that the Real UID and the Effective UID are the same, so it considers it safe and doesn't ignore the LD_* environment variable.

![](screenshots2/myprog3.png)

### Finally, when running it with another user's privileges, `user1`, and Set-UID permissions, we can see that it runs the system function since both UIDs are different, which the loader considers dangerous and ignores.

![](screenshots2/myprog4.png)

## Invoking External Programs Using system() versus execve()

### The goal of this task is to see the difference between the `system()` and `execve()` functions and why one of them is less secure.

### The following program acts as root and is supposedly designed to give a programmer the privilege of running the program without rewriting or deleting any system files. The problem is that in the first run, `system()` is being used, which is only supposed to receive the `/bin/cat` command and the name of the file to look up; however, by adding a `;`, we are injecting another command, and since it's a root program, it will execute it no matter what it is. For example, we can compromise the entire integrity of the system by deleting a file that we aren't supposed to be able to touch.

![](screenshots2/catall1.png)

### To demonstrate this, we created a file that only root can modify and then deleted it using the `catall` program. As you can see in the image below, the program successfully deleted the file while running as a normal user.

![](screenshots2/rmcatall.png)

### Now we'll comment out the `system()` function and uncomment the `execve()` function. We compile, grant root privileges and Set-UID again, and we see that this time the command injection doesn't work. This happens because the `execve()` function talks directly to the kernel, unlike `system()` which calls the shell; here the program identifies that the executable is /bin/cat and the text string is the file to look for, which makes it search for a file literally named `test.txt; rm /etc/file.txt`.

![](screenshots2/catall4.png) ![](screenshots2/catall3.png) 

## Capability Leaking

### The goal of this task is to demonstrate what is known as a capability leak. It's not an error in the program's logic or purpose, but rather an oversight by the programmer. The program's purpose is to open a file descriptor with root privileges and then revoke them. The problem is that the file wasn't closed; the program launches a new shell where the file descriptor remains open and is inherited by the shell, allowing a normal user to access that file without having root privileges.

![](screenshots2/capleak.png)

![](screenshots2/2.9.png) ![](screenshots2/2.9.2.png)