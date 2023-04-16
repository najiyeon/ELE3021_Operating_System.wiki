<aside>
☁️ 2023-1 Operating System(ELE3021/12300) Project #1
: Implement simple scheduler on xv6

Dept. of Computer Science, Hanyang University 2021038122 Jiyeon Na

</aside>

[https://www.notion.so/LAB-System-call-and-User-Program-6fee1f1d9d724b15ad084562657aa5a8?pvs=2](https://www.notion.so/LAB-System-call-and-User-Program-6fee1f1d9d724b15ad084562657aa5a8)

[https://github.com/san9w9n/2022_ELE3021_OS/blob/master/OS/xv6-public/proc.c](https://github.com/san9w9n/2022_ELE3021_OS/blob/master/OS/xv6-public/proc.c)

[https://github.com/YooDonggwan/ELE3021/blob/master/xv6-public/proc.c](https://github.com/YooDonggwan/ELE3021/blob/master/xv6-public/proc.c)

# Design

명세에서 요구하는 조건에 대해서 어떻게  구현할 계획인지, 어떤 자료구조와 알고리즘이 필요한지, 자신만의 디자인을 서술합니다.

# Implement

→ All code details are written in the **annotation**

## Implement required system calls

### yield()

- Give up the CPU for one scheduling round

In xv6, ‘***yield***’ is defined in ***proc.c*** by default.

```c
// Give up the CPU for one scheduling round.
void
yield(void)
{
  acquire(&ptable.lock);  //ensure that no other process can access while 'yield' is running
  myproc()->state = RUNNABLE; //set the current process's state to 'RUNNABLE'
  sched(); //selects the next process to run
  release(&ptable.lock); //release lock
}
```

### getLevel()

- Returns the level of the queue to which the process belongs

Add ‘***queueLevel***’ to the ‘***proc***’ structure in ***proc.h***

```c
...
struct proc {
  uint sz;
...
	**int queueLevel;              // The level of the queue to which the process belongs**
...
```

Implement ‘***getLevel()***’ function in ***proc.c***

```c
//Returns the level of the queue to which the process belongs
int
getLevel(void)
{
  struct proc *p = myproc(); //declaring a pointer and assigning it to myproc()
  if (p == 0) { //if myproc() returns a null value
    return -1; //error indicating that the system call has failed
  }
  return p->queueLevel; //returns the level of queue
}
```

### setPriority()

- Set the priority of the process of the corresponding pid

Add ‘***priority***’ to the ‘***proc***’ structure in ***proc.h***

```c
...
struct proc {
  uint sz;
...
	**int priority;                // Process priority**
...
```

Implement ‘***setPriority()***’ function in ***proc.c***

- Declared ***‘*current_proc’***, and ***‘*parent_proc’*** to *check that the process with the specified pid is a child process of the calling process.*

```c
//Set the priority of the process of the corresponding pid
void
setPriority(int pid, int priority)
{
  if(priority < 0 || priority > 3){ //checks whether the priority argument is within a valid range (0~3)
		cprintf("Invalid priority value: %d\n", priority);
    return; //the priority argument is invalid
  }

  struct proc *current_proc, *parent_proc; //declaring current and prarent process pointer

  acquire(&ptable.lock); //acquires lock to ensure that it has exclusive access to the process table
  parent_proc = myproc(); ////assigning parent_proc to the current process

  /* loop through all the processes in the process table */
  for(current_proc = ptable.proc; current_proc < &ptable.proc[NPROC]; current_proc++){
		/* checks if the pid of the current process matches the input pid 
		and if the parent of the current process matches the parent_proc */
    if(current_proc->pid == pid && current_proc->parent == parent_proc){
      current_proc->priority = priority; //the priority of the process is set to the input priority
      release(&ptable.lock); //release lock
      return;
    }
  }

  release(&ptable.lock); //release lock if process with the specified pid was not found
}
```

### priorityBoosting()

- Implement priority boosting to prevent starvation

Add ‘***timeQuantum***’ to the ‘***proc***’ structure in ***proc.h***

```c
...
struct proc {
  uint sz;
...
	**int timeQuantum;             // Process time quantum**
...
```

Implement ‘***priorityBoosting()***’ function in ***proc.c***

```c
//Implement priority boosting to prevent starvation
void
priorityBoosting(void)
{
  struct proc *p; //declaring a pointer

  ticks = 0; //reset global tick count to 0

  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    p->queueLevel = 0; //all processes are rebalanced to the L0 queue
    p->priority = 3; //reset priority of all processes to 3
    p->timeQuantum = 0; //the time quantum of all processes is initialized
  }
}
```

### schedulerLock()

- Ensure that the process is scheduled with priority.

Define a global variable ‘***scheduler_locked***’ to keep track of the lock in ***proc.c***

```c
int scheduler_locked = 0; //global variable to keep track of scheduler lock
```

Implement ‘***schedulerLock()***’ function in ***proc.c***

```c
//Ensure that the process is scheduled with priority
void
schedulerLock(int password)
{
  struct proc *p = myproc(); //declaring a pointer and assigning it to the current process

  if(password != 2021038122){
    cprintf("Incorrect password!, pid: %d, time quantum: %d, current queue level: %d\n", p->pid, p->timeQuantum, p->queueLevel);
    kill(p->pid); //kill the process
    return;
  }

  ticks = 0; //reset global tick count to 0

  scheduler_locked = 1; //set scheduler lock to true
}
```

### schedulerUnlock()

- Stops the process from being scheduled with priority.

Implement ‘***schedulerUnlock()***’ function in ***proc.c***

```c
//Stops the process from being scheduled with priority.
void
schedulerUnlock(int password)
{
  struct proc *p = myproc(); //declaring a pointer and assigning it to the current process

  if(password != 2021038122){
    cprintf("Incorrect password!, pid: %d, time quantum: %d, current queue level: %d\n", p->pid, p->timeQuantum, p->queueLevel);
    kill(p->pid); //kill the process
    return;
  }

  scheduler_locked = 0; //set scheduler lock to false

  p->queueLevel = 0; //move to L0 queue
  p->priority = 3; //set priority to 3
  p->timeQuantum = 0; //reset time quantum
}
```

### Common : Add system calls

1. Declare the functions in ***defs.h***

```c
...
// proc.c
int             cpuid(void);
...
void            yield(void);
**int             getLevel(void);
void            setPriority(int, int);
void            priorityBoosting(void);
void            schedulerLock(int);
void            schedulerUnlock(int);**
...
```

1. Implement a wrapper function to call the function in ***sysproc.c***

***sys_yield***

```c
void
sys_yield(void)
{
  yield();
}
```

***sys_getLevel***

```c
int
sys_getLevel(void)
{
  return getLevel();
}
```

***sys_setPriority***

- retrieves an integer argument from user space, and passes it to the **`setPriority()`** function

```c
void
sys_setPriority(void)
{
  int pid, priority;

  if(argint(0, &pid) < 0 || argint(1, &priority) < 0){
    return; //argument retrieve failed
  }

  setPriority(pid, priority); //call wrapped function
}
```

***sys_priorityBoosting***

```c
void
sys_priorityBoosting(void)
{
  priorityBoosting();
}
```

***sys_schedulerLock***

- retrieves an integer argument from user space, and passes it to the **`schedulerLock()`** function

```c
void
sys_schedulerLock(void)
{
  int password;

  if(argint(0, &password) < 0){
    return; //argument retrieve failed
  }

  schedulerLock(password);
}
```

***sys_schedulerUnlock***

- retrieves an integer argument from user space, and passes it to the **`schedulerUnlock()`** function

```c
void
sys_schedulerUnlock(void)
{
  int password;

  if(argint(0, &password) < 0){
    return; //argument retrieve failed
  }

  schedulerUnlock(password);
}
```

1. Register the new system call in ***syscall.h*** and ***syscall.c***

***syscall.h***

```c
...
#define SYS_yield               23
#define SYS_getLevel            24
#define SYS_setPriority         25
#define SYS_priorityBoosting    26
#define SYS_schedulerLock       27
#define SYS_schedulerUnlock     28
```

***syscall.c***

```c
...
extern void sys_yield(void);
extern int sys_getLevel(void);
extern void sys_setPriority(void);
extern void sys_priorityBoosting(void);
extern void sys_schedulerLock(void);
extern void sys_schedulerUnlock(void);
...
[SYS_yield ]            sys_yield,
[SYS_getLevel]          sys_getLevel,
[SYS_setPriority]       sys_setPriority,
[SYS_priorityBoosting]  sys_priorityBoosting,
[SYS_schedulerLock]     sys_schedulerLock,
[SYS_schedulerUnlock]   sys_schedulerUnlock,
```

1. Declare the function in ***user.h***

```c
...
// system calls
int fork(void);
...
**void yield(void);
int getLevel(void);
void setPriority(int, int);
void priorityBoosting(void);
void schedulerLock(int);
void schedulerUnlock(int);**
```

1. Add a new macro in ***usys.S***

```c
SYSCALL(yield)
SYSCALL(getLevel)
SYSCALL(setPriority)
SYSCALL(priorityBoosting)
SYSCALL(schedulerLock)
SYSCALL(schedulerUnlock)
```

### Iterrupt implementation

1. Define trapno value in ***traps.h***

```c
#define T_LOCK          129     // call schedulerLock()
#define T_UNLOCK        130     // call schedulerUnlock()
```

1. In ***trap.c***, add a part that handles interrupts 129 and 130

```c
void
trap(struct trapframe *tf)
{
...
	case T_LOCK:
	    schedulerLock(2021038122);
	    exit();
	    break;
	case T_UNLOCK:
	  schedulerUnlock(2021038122);
	  exit();
	  break;
```

1. IDT table initialization in ***trap.c***

```c
void
tvinit(void)
{
...
	SETGATE(idt[T_LOCK], 1, SEG_KCODE<<3, vectors[T_USERCALL], DPL_USER); // 129 interrupt
  SETGATE(idt[T_UNLOCK], 1, SEG_KCODE<<3, vectors[T_USERCALL], DPL_USER); // 130 interrupt
```

## MLFQ Scheduler

### 

# Result

컴파일 및 실행 과정과, 해당 명세에서 요구한 부분이 정상적으로 동작하는 실행 결과를 첨부하고, 이에 대한 동작 과정에 대해 설명합니다.

# Trouble shooting

과제를 수행하면서 마주하였던 문제와 이에 대한 해결과정을 서술합니다. 혹여 문제를 해결하지 못하였다면 어떤 문제였고 어떻게 해결하려 하였는지에 대해서 서술합니다.
