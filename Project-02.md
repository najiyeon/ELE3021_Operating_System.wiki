# Project #2

<aside>
☁️ 2023-1 Operating System(ELE3021/12300) Project #2  

: Process Management & LWP     
Dept. of Computer Science, Hanyang University 2021038122 Jiyeon Na

</aside>

# Design

## Process Management

### Process with various stack size

xv6 allocates one stack page and one guard page at exec. Implement the exec2 system call that allocates the desired number of stack pages.

### Process memory limitation

- Limits the maximum amount of memory that can be allocated for a specific process.
- When a user program allocates additional memory, it should not be allocated if it exceeds the memory limit of the process.
- There is no limit when a process is first created, and this limit can be set later via a system call.

### Process Manager

Create a user program that can check and manage information of currently running processes.

- After execution, commands are entered one by one and operated until the end command comes in.
- The name of the program is pmanager.

pmanager supports the following commands.

- **list**
    - Print information about currently running processes(***RUNNING, RUNNABLE, SLEEPING***).
    - The name of each process, pid, number of stack pages, allocated memory size, and maximum memory limit are output.
    - No output in case of thread.
- **kill &lt;pid&gt;**
    - Kill the process with pid. It uses the existing kill system call of xv6, and outputs success or failure.
- **execute &lt;path&gt; &lt;stacksize&gt;**
    - The program located in the `path` is executed with pages for stack as many as `stacksize`.
    - There is only one argument passed to the program, and the `path` is put in argument 0.
    - Pamanager should be executed continuously without waiting for the executed program to end.
    - Print a message on failure.
- **memlim &lt;pid&gt; &lt;limit&gt;**
    - Set the memory limit of the process with pid to limit.
    - Print success.
- **exit**
    - Close pmanager.

## Light-Weight Process (LWP)

- Processes run independently of each other, do not share resources, and have separate address spaces and file descriptors.
- Pthread is an API mainly used to develop parallel programs in Unix-type operating systems, and is one of the representative implementations of LWP.
- Light-wight process (LWP) is a concept that enables multitasking at the user level by sharing resources and address space with other LWPs.
- In xv6, only Process is implemented. Therefore, this project aim to implement an LWP that functions as a thread.

### thread_create

- Create and start a new thread.
    - `thread` : Specifies the tid of the thread.
    - `start_routine`: Specifies the function the thread will start. A new thread is started in the function pointed to by `start_routine`.
    - `arg` : The argument to be passed to the `start_routine` of the thread.
    - return : Returns 0 if the thread was created successfully, or -1 if there is an error.
1. Allocate thread using `allocproc()`.
2. Find the main thread and allocate stack. One for guard page, one for user stack.
3. Set the new thread’s page table to main thread’s page table to share it.
4. Initialize thread informations(tid, sz, parent, main, pid, tf,..).
5. Set the stack of the new thread(return address and argument) and copies the contents to the thread's stack area.
6. Copies main thread’s file descriptor.
7. Put the thread into RUNNABLE state.

### thread_exit

- Terminate the thread and return a value.
- All threads must be terminated through this function.
- It does not take into account the case of reaching the end of the start function and exiting.

Save the return value and change the state of the process to ZOMBIE. It works almost the same as `exit()`.

### thread_join

- Waits for the thread to terminate, and returns the value returned by the thread through `thread_exit()`.
- Returns immediately if the thread has already exited.
- After a thread terminates, resources allocated to the thread must be reclaimed and cleaned up. (page tables, memory, stack, etc.)

Finds the thread corresponding to the tid and clears it. Since the page table is shared, it is not freed.

## Modify System Calls

For threads to work properly as a process in xv6, multiple system calls must support threads.
Modify the following system calls to make sure that even if the system call is called from multiple threads at the same time, it should work normally.

### fork

When fork is called on a thread, the existing fork routine will run without problems.

- It copies the contents of that thread's address space and start a new process.
- It also can waits with the wait system call.

Only a part of the code for copying the new variables of the proc structure was added, and there was no special modification regarding the thread implementation.

### exec

- When exec is executed, all threads of the existing process is cleaned up.
- One thread starts a new process and the other threads are terminated.

### sbrk

- Even if multiple threads request memory allocation at the same time, the allocated space must not overlap and should be able to allocate correctly.
- Memory allocated by sbrk can be shared by all threads within a process.

**kill**, **sleep**, **pipe** system calls are not modified.

# Implement

## Process Management

### Process with various stack size

Implement `int exec2(char *path, char **argv, int stacksize)` in ***‘exec.c’***.

- The first two arguments have the same meaning as the conventional exec system call.
- In `stacksize`, the number of pages for stack is passed.
    - `stacksize` is an integer between 1 and 100
    - One guard page is always allocated, and it is directly below the stack pages on the virtual address.

Add `stacksize` to proc structure.

```c
struct proc {
...
	int stacksize;               // Number of stack pages
}
```

Based on the existing `exec()` function, only the portion related to `stacksize` has been modified. A code has been added to check whether `stacksize` is an integer between 1 and 100. If it is within the valid range, the function allocates `stacksize` number of stack pages along with one guard page. And it also stores the number of stack pages to `stacksize` in proc structure.

```c
int
exec2(char *path, char **argv, int stacksize)
{
...
	// Check if stacksize is in range
	  if(stacksize <1 || stacksize >100){
		cprintf("[exec2] stacksize is out of range!\n");
	    return -1;
	  }
	  
	  stacksize++; // for guard page
	
	  // Allocate stack pages at the next page boundary.
	  // Make the first inaccessible. Use the remaining pages as the user stack.
	  sz = PGROUNDUP(sz);
	  if((sz = allocuvm(pgdir, sz, sz + stacksize*PGSIZE)) == 0)
	    goto bad;
	  clearpteu(pgdir, (char*)(sz - stacksize*PGSIZE));
	  sp = sz;
...
	curproc->stacksize = stacksize - 1; // store number of stack pages
...
}
```

### Process memory limitation

Implement int `setmemorylimit(int pid, int limit)` in ***‘proc.c’***.

- Specifies the memory limit of the process corresponding to the `pid` in bytes.
- The value of `limit` is an integer greater than or equal to 0. If it is a positive number, it has a memory limit of that size, and if it is 0, there is no limit.
- Returns -1 in the following cases:
    - If the `limit` is smaller than the previously allocated memory
    - If `pid` doesn't exist
    - If `limit` is negative
- Returns 0 if it worked normally.

Add `memory_limit` to proc structure.

```c
struct proc {
...
	int memlim;                  // Memory limit
}
```

Implement `setmemorylimit()` in ***‘proc.c’***.

```c
// Specifies the memory limit of the process corresponding to the pid in bytes
int
setmemorylimit(int pid, int limit)
{
  struct proc *p;
  int pidCheck = 0;

  // Check if the value of limit is an integer greater than or equal to 0
  if(limit < 0){
    cprintf("[setmemorylimit] limit is negative!\n");
    return -1;
  }

  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid){
      if(limit < p->sz){
        cprintf("[setmemorylimit] limit is smaller than the previously allocated memory!\n");
        return -1;
      }
      p->memlim = limit;
      pidCheck = 1; // pid exists
    }
  }
  release(&ptable.lock);

  if(pidCheck == 0){
    cprintf("[setmemorylimit] pid doesn't exist!\n");
    return -1;
  }

  return 0;
}
```

### Process Manager

Create user program ‘***pmanager.c’***.

Receive commands line by line from the console through `getcmd()`.  These codes took some of the codes from ‘***sh.c’*** and modified them to fit the operation of the process manager.

```c
int
main(void)
{
  static char buf[BUFFERSIZE];
  int fd;

  // Ensure that three file descriptors are open.
  while((fd = open("console", O_RDWR)) >= 0){
    if(fd >= 3){
      close(fd);
      break;
    }
  }

  // Read and run input commands.
  while(getcmd(buf, sizeof(buf)) >= 0){
```

```c
int
getcmd(char *buf, int nbuf)
{
  printf(2, "pmanager > ");
  memset(buf, '0', nbuf);
  gets(buf, nbuf);
  if(buf[0] == 0) // EOF
    return -1;
  return 0;
}
```

### Process Manager : list

This is the code part processed by pmanager program when list command is received.

```c
...
if(buf[0] == 'l' && buf[1] == 'i' && buf[2] == 's' && buf[3] == 't' && (buf[4] == ' ' || buf[4] == '\n')){
      // Print the information of the currently runnig processes
      pmanagerList();
      continue;
    }
...
```

System call `pmanagerList` is defined in ‘***proc.c’*** to obtain and output process information.

```c
void
pmanagerList()
{
  cprintf("-------------------------------------------------------------\n");
  cprintf("|NAME           |PID       |STACKSIZE |MEMORY    |MEMLIM    |\n");
  struct proc *p;
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->tid <= 0){ // no output in case of thread
      if(p->state == RUNNABLE || p->state == RUNNING || p->state == SLEEPING){
        cprintf("-------------------------------------------------------------\n");

        int padding = 15 - strlen(p->name);
        cprintf("|%s", p->name);
        while(padding > 0){
          cprintf(" ");
          padding--;
        }

        alignedPrint(p->pid, 9);
        alignedPrint(p->stacksize, 9);
        alignedPrint(p->sz, 9);
        alignedPrint(p->memlim, 9);
        cprintf("|\n");
      }
    }
  }
  release(&ptable.lock);
  cprintf("-------------------------------------------------------------\n");
}
```

When printing information, the `alignedPrint()` function is additionally defined for aligned output.

```c
void
alignedPrint(int temp, int count)
{
      cprintf("|%d", temp);
      while(temp >= 10){
        temp /= 10;
        count--;
      }
      while(count > 0){
        cprintf(" ");
        count--;
      }
}
```

### Process Manager : kill <pid>

Get the pid from the buffer using `atoi()`.

```c
// 'kill' command
    else if(buf[0] == 'k' && buf[1] == 'i' && buf[2] == 'l' && buf[3] == 'l' && buf[4] == ' '){
        // Kill the process with the cerresponding pid
        // Get pid
        int pid = 0;

        pid += atoi(&buf[5]);

        // printf(1, "pid: %d\n", pid);

        // Print success
        if(kill(pid) == -1){
            printf(1, "kill failed!\n");
        }
        else{
            printf(1, "kill success!\n");
        }
        continue;
    }
```

### Process Manager : execute <path> <stacksize>

Execution with pages for stack as many as stacksize is done with the previously implemented `exec2()` system call. In addition, in order to continuously run pamanager in the background without waiting for the end of the executed program, it was implemented by referring to the `case BACK:` code in `runcmd()` of ***'sh.c'***. If you `fork()` a child and the child `fork()` another child and then executes the child of the child, the process can run in the background without waiting for the child.

```c
// 'execute' command
    else if(buf[0] == 'e' && buf[1] == 'x' && buf[2] == 'e' && buf[3] == 'c' && buf[4] == 'u' && buf[5] == 't' && buf[6] == 'e' && buf[7] == ' '){
        char path[60];
        memset(path, '\0', sizeof(path));
        char *argv[MAXARG];
        int stacksize = 0;
        int i = 0;

        while(buf[8+i] != ' ' && buf[8+i] != '\n'){
            path[i] = buf[8+i];
            i++;
        }
        i++;

        stacksize += atoi(&buf[8+i]);

        // printf(1, "path: %s stacksize: %d\n", path, stacksize);

        argv[0] = path;
        argv[1] = 0;

        int pid = fork();
        if(pid == 0){
            pid = fork();
            if(pid == 0){
                if(exec2(path, argv, stacksize) < 0){
                  printf(1, "execute failed!\n");
                }
            }
            exit();
        }
        else if(pid > 0){
            wait();
        }
        else{
            printf(1, "fork failed!\n");
        }
        continue;
    }
```

### Process Manager : memlim <pid> <limit>

After receiving two parameters(`pid` and `limit`), using `atoi()`, call the previously implemented `setmemorylimit()` system call.

```c
// 'memlim' command
    else if(buf[0] == 'm' && buf[1] == 'e' && buf[2] == 'm' && buf[3] == 'l' && buf[4] == 'i' && buf[5] == 'm' && buf[6] == ' '){
        int pid = 0;
        int limit = 0;
        int i = 0;

        pid += atoi(&buf[7]);

        while(buf[7+i] != ' ' && buf[7+i] != '\n'){
            i++;
        }
        i++;

        limit += atoi(&buf[7+i]);

        // printf(1, "pid: %d limit: %d\n", pid, limit);

        // Print success
        if(setmemorylimit(pid, limit) == -1){
            printf(1, "memlim failed!\n");
        }
        else{
            printf(1, "memlim success!\n");
        }
        continue;
    }
```

### Process Manager : exit

End by breaking the looping statement reading the command line.

```c
// 'exit' command
    else if(buf[0] == 'e' && buf[1] == 'x' && buf[2] == 'i' && buf[3] == 't' && (buf[4] == ' ' || buf[4] == '\n')){
        // Exit pmanager
        break;
    }
```

## Light-Weight Process (LWP)

### Struct definition

Declare type `thread_t` in ***‘types.h’*** header file.

```c
typedef int thread_t;
```

Add `tid`, `*main` and `*retval` in ***proc*** structure.

```c
// Per-process state
struct proc {
...
	thread_t tid;                // Thread id
  struct proc *main;           // Main thread
  void *retval;                // Return value for thread join
...
```

### thread_create()

Implement `int thread_create(thread_t *thread, void *(*start_routine)(void *), void *arg)` in ***‘proc.c’***.

The basic framework refers to the existing `fork()` and `exec()` functions, and is slightly modified to implement threads. If the main thread of the current process exists, it becomes the main thread, and if the current process’s main thread does not exist, the `curproc` becomes the main thread and the stack is allocated. And the page table is shared by the threads, and other thread-related values including the `sz` value are initialized accordingly.

```c
int
thread_create(thread_t *thread, void *(*start_routine)(void *), void *arg)
{
  // acquire(&sbrklock);
  struct proc *np;
  struct proc *p;
  struct proc *curproc = myproc();
  struct proc *main;
  int i;
  uint sz, sp, ustack[3+1];
  pde_t* pgdir;

  // cprintf("create thread!\n");

  // Allocate thread
  if((np = allocproc()) == 0){
    cprintf("thread allocate failed!\n");
    return -1;
  }
  nextpid--;

  acquire(&ptable.lock);

  // Find main thread
  if(curproc->main != 0){
    main = curproc->main;
  }
  else{
    main = curproc;
  }

  // Allocate stack
  // Make the first inaccessible. Use the second as the user stack.
  sz = main->sz;
  main->sz += 2*PGSIZE; 
  // pgdir = main->pgdir;
  pgdir = main->pgdir;
  sz = PGROUNDUP(sz);
  if((sz = allocuvm(pgdir, sz, sz + 2*PGSIZE)) == 0){
    cprintf("[thread_create] stack allocate failed!\n");
    return -1;
  }
  clearpteu(pgdir, (char*)(sz - 2*PGSIZE));
  sp = sz;
  main->sz = sz;

  // Share page table
  np->pgdir = main->pgdir;

  // Thread initialization
  np->tid = nexttid;
  *thread = np->tid;
  nexttid++;
  np->sz = main->sz;
  np->parent = main->parent;
  np->main = main;
  np->pid = main->pid;
  *np->tf = *main->tf;

  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == main->pid){
      p->sz = sz;
      switchuvm(p);
    }
  }

  // Set the stack of the new thread
  ustack[0] = 0xffffffff;  // fake return PC
  ustack[1] = (uint)arg;   // argument value passed to the execution function

  // Copies the contents of the ustack to the thread's stack area
  sp -= 8;
  if(copyout(pgdir, sp, ustack, 8) < 0){
    cprintf("[thread_create] stack copy failed!\n");
    return -1;
  }

  // Commit to the user image.
  np->tf->eax = 0;
  np->tf->eip = (uint)start_routine;
  np->tf->esp = sp;
  np->stacksize = 1;

  for(i = 0; i < NOFILE; i++)
    if(main->ofile[i])
      np->ofile[i] = filedup(main->ofile[i]);
  np->cwd = idup(main->cwd);

  safestrcpy(np->name, main->name, sizeof(main->name));

  // switchuvm(main);
  switchuvm(curproc);

  // Put the thread into RUNNABLE state
  np->state = RUNNABLE;
  release(&ptable.lock);
  // release(&sbrklock);

  // cprintf("create end!\n");

  return 0;
}
```

### thread_exit()

Implement `void thread_exit(void *retval)` in ***‘proc.c’***.

- `retval` : This is the value to be received from the `thread_join()` function after terminating the thread.

It was implemented by adding only the part that saves `retval` by referring to the `exit()` function of the existing xv6.

```c
void
thread_exit(void *retval)
{
  struct proc *curproc = myproc();
  struct proc *p;
  int fd;

  if(curproc == initproc)
    panic("init exiting");

  // Close all open files.
  for(fd = 0; fd < NOFILE; fd++){
    if(curproc->ofile[fd]){
      fileclose(curproc->ofile[fd]);
      curproc->ofile[fd] = 0;
    }
  }

  begin_op();
  iput(curproc->cwd);
  end_op();
  curproc->cwd = 0;

  acquire(&ptable.lock);

  // Main thread might be sleeping in wait().
  if(curproc->main != 0){
    wakeup1(curproc->main);
  }

  // Pass abandoned children to init.
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->parent == curproc){
      p->parent = initproc;
      if(p->state == ZOMBIE)
        wakeup1(initproc);
    }
  }

  // Save retval for join function
  curproc->retval = retval;

  // Jump into the scheduler, never to return.
  curproc->state = ZOMBIE;
  sched();
  panic("zombie exit");
}
```

### thread_join()

Implement `int thread_join(thread_t thread, void **retval)` in ***‘proc.c’***.

- `thread`: ID of the thread to join.
- `retval` : Saves the value returned by the thread.
- return : Returns 0 if joined normally, otherwise returns -1.

Implemented by referring to the existing `wait()` function of xv6. Since the page table is shared between threads, the `pgdir` releasing part was deleted, and code to clear thread-related values was added.

```c
int
thread_join(thread_t thread, void **retval)
{
  struct proc *p;
  struct proc *curproc = myproc();
  int havekids;
  
  acquire(&ptable.lock);
  for(;;){
    havekids = 0;
    // Scan through table looking for thread
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->tid != thread)
        continue;
      havekids = 1;
      // check = 1;
      if(p->state == ZOMBIE){
        // Found one.
        // Save the return value
        *retval = p->retval;

        // Clear thread
        kfree(p->kstack);
        p->kstack = 0;
        p->pid = 0;
        p->tid = 0;
        p->parent = 0;
        p->main = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;

        release(&ptable.lock);
        return 0;
      }
    }

    // No point waiting if we don't have any children.
    if(!havekids || curproc->killed){
      release(&ptable.lock);
      return -1;
    }

    // Wait for thread to exit.
    sleep(curproc, &ptable.lock);  //DOC: wait-sleep
  }
}
```

## Modify System Calls

### fork

Add code so that the child process copies the `stacksize` and `memlim` of the parent process.

```c
int
fork(void)
{
...
	np->stacksize = curproc->stacksize;
  np->memlim = curproc->memlim;
```

### exec

If `exec()` is called, set the current thread to main thread and kill all threads of the process except the current process(thread).

```c
if(curproc->tid > 0){
    // Set the current thread to main thread
    curproc->main->tid = curproc->tid;
    curproc->tid = 0;
    curproc->parent = curproc->main->parent;
    curproc->main = 0;
  }

  // Kill all threads of the process except the current process(thread)
  exec_kill(curproc->pid);
```

`exec_kill()` is additionally implemented in ***‘proc.c’*** to exit all the threads.

```c
int
exec_kill(int pid)
{
  struct proc *p;

  // Exit all the threads
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid && p->tid > 0){
      // Clear thread
      kfree(p->kstack);
      p->kstack = 0;
      p->pid = 0;
      p->tid = 0;
      p->parent = 0;
      p->name[0] = 0;
      p->killed = 0;
      p->state = UNUSED;
    }
  }
  release(&ptable.lock);
  return 0;
}
```

### sbrk

`growproc()` is modified since the `sys_sbrk()` function calls `growproc()` to allocate memory. It acquires a lock to prevent multiple threads from accessing the page table at the same time. Also, it is always the main thread that allocates memory, and uses and updates the `sz` of the main thread. And updates all thread’s `sz` to the main thread’s `sz`.

```c
int
growproc(int n)
{
  acquire(&sbrklock);
  uint sz;
  struct proc *curproc = myproc();
  struct proc *p;
  acquire(&ptable.lock);

  if(curproc->main != 0)
    curproc = curproc->main;

  sz = curproc->sz;
  if(n > 0){
    if((sz = allocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  } else if(n < 0){
    if((sz = deallocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  }
  curproc->sz = sz;

  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == curproc->pid)
    p->sz = sz;
  }

  release(&ptable.lock);
  switchuvm(curproc);
  release(&sbrklock);
  return 0;
}
```

# Result

**Execution environment : Macbook Pro, M1, 2020 - macOS Ventura 13.3**

exectution process 1 : Enter the following command in the ***xv6-public*** folder.

```bash
make
make fs.img
./bootxv6.sh
```

exectution process 2 : If xv6 boots normally, run test programs.

```bash
$ pmanager
$ thread_test
$ thread_exec
$ thread_exit
$ thread_kill
```

## Pmanager

**list**

<img width="640" alt="1" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/1b299a8b-2583-460a-b93b-efe19f87beec">


**exit**

<img width="634" alt="2" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/46ade34d-b87b-454c-adf3-7689fe49a953">


**memlim &lt;pid&gt; &lt;limit&gt;**

<img width="631" alt="3" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/1a9c7832-67d8-4c5a-8646-53d2520ace91">


**execute &lt;path&gt; &lt;stacksize&gt;**

<img width="634" alt="4" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/2f883224-3dca-4eff-b824-a3a2b30ed353">


**kill &lt;pid&gt;**

<img width="634" alt="5" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/548a1d14-217a-45ae-ab95-e6c5f18f89aa">

<img width="636" alt="6" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/d8d393b6-54aa-4d4d-84d6-1630a740116f">


### list

As shown in the above result, if you execute pmanager and enter the ***list*** command, a list of running processes is output.

### exit

When ***exit*** is entered, pmanager is terminated.

### **memlim &lt;pid&gt; &lt;limit&gt;**

Through the ***memlim*** command, you can check that the memory limit of the process corresponding to the relevant pid is set.

### **execute &lt;path&gt; &lt;stacksize&gt;**

To check whether the ***execute*** command works normally, the existing zombie program in xv6 was used. In the existing code, the sleep time was increased so that the list could be output to check the result. 

**zombie.c**

```c
// Create a zombie process that
// must be reparented at exit.

#include "types.h"
#include "stat.h"
#include "user.h"

int
main(void)
{
  if(fork() > 0)
    sleep(2000);  // Let child exit before parent.
  exit();
}
```

As you can see from the above result, the program is executed with the execute command, and you can see that the stacksize is specified according to the stacksize input. In addition, since the zombie process is created through `fork()`, it is also possible to check that it was created by copying the parent's memory limit as it is.

### kill &lt;pid&gt;

The ***kill*** command was also tested by running the zombie program to create a zombie process and terminating with the kill command, and you can confirm that it works normally. Also, it is possible to confirm that pmanager is terminated when kill 3 (pmanager's pid) is executed.

## LWP

**thread_test (1)**

<img width="315" alt="7" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/c3b9c6e3-9ece-4ec4-94f8-02683b7411f3">


**thread_test (2)**

<img width="414" alt="8" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/f6c0a342-7e8f-4c1d-9c9b-0ec757282fcd">


**thread_test (3)**

<img width="759" alt="9" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/42011c96-5e30-48b6-9ee8-e94107df8e7a">


**thread_exec**

<img width="239" alt="10" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/2a659513-f3e5-424a-9d58-fbab2b056510">


**thread_exit**

<img width="450" alt="11" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/69ccfdad-4334-4370-a59b-c17aac6a5144">


**thread_kill**

<img width="679" alt="12" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/075970b9-7a00-40e4-988d-118485de7e8f">


### **thread_test (1)**

By successfully passing test 1, it can be confirmed that the basic functions of the thread API (create, exit, join) and memory sharing between threads are well established.

### **thread_test (2)**

You can see that it works correctly when `fork()` is performed within a thread. Since the child process and the parent process did not share the address space, no error message was displayed.

### **thread_test (3)**

The problem of trap occurrence in the sbrk test was solved, but for some reason, the test failed. I expected it to be a synchronization problem between threads, but I couldn't solve it.

### thread_exec

One of the created threads executes the **hello_thread** program with `exec()`. Also, the moment `exec()` is executed, all other threads are terminated, so you can see that it works well without any error messages.

### thread_exit

When `exit()` is called from one thread, all threads within that process are terminated. And you can see that exiting to the shell immediately after the ‘***Exiting...’*** output shows that it is working normally.

### thread_kill

After the program is split into two processes through fork, each creates 5 threads. One of the threads in the parent process kills the child process. The threads of the parent process are not affected by the kill, and only the threads of the child processes are terminated immediately, and the message ***‘This code should be executed 5 times.’*** is displayed 5 times. Also, the test passed successfully without any zombie processes occurring.

# Trouble shooting

### Mixed output issue in multi-threaded environment

In a multi-threaded environment, I encounter a situation where threads are executing concurrently and the output results get mixed up. To preserve the atomicity of `printf()` and avoid such issues, I attempted to add a spinlock to the `printf()` function in the ***‘printf.c’*** file. However, I faced conflicts when adding the **‘*defs.h’*** header file in ***‘printf.c’*** , making the implementation of the lock more complex. Modifying the xv6 source code, especially the core components like `printf()`, requires careful consideration and understanding of the system's design. As a result, I was unable to resolve the issue and left it as it is.

### thread_test: trap 14

Trap 14 continued to occur in Test 3: Sbrk test of thread_test. 

This is a problem caused by the `sz` value not being synchronized between threads. When the code below was added to `thread_create()`, the trap did not occur.

```c
for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == main->pid)
      p->sz = sz;
  }
```
