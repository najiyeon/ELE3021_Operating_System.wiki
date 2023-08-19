# Project #1

<aside>
☁️ 2023-1 Operating System(ELE3021/12300) Project #1
<br>: Implement simple scheduler on xv6

Dept. of Computer Science, Hanyang University 2021038122 Jiyeon Na

</aside>

# Design

## Scheduler Overview

**Scheduler operation overview**

![mlfq_scheduler_design drawio](https://user-images.githubusercontent.com/113894257/233838172-28b96e8d-7cd1-45e7-a5e0-0752df091179.png)

**Process's queue movement path**

![mlfq_process drawio](https://user-images.githubusercontent.com/113894257/233838217-61501349-6daf-4c3e-ac20-7925bac7591e.png)

**The flow chart above shows the overall operation process of scheduler and the path the process moves through the queue.**

### Scheduler operation overview

1. The scheduler checks if there is a process that needs to be processed always first (a process with **schedulerLock** applied), and if so, that process monopolizes the CPU.
2. If there is no schedulerlocked process, check if there is a **RUNNABLE** process in the **L0 queue**, and if so, allocate CPU to that process, and then go to the beginning of the scheduler.
3. If there is no RUNNABLE process in L0, check if there is a **RUNNABLE** process in the **L1 queue**, and if so, allocate CPU to that process and go to the beginning of the scheduler.
4. If there is no RUNNABLE process in L1, check if there is a **RUNNABLE** process in the **L2 queue**, and if not, go to the beginning of the scheduler.
5. If there is a RUNNABLE process in L2, find the process with the **highest priority**, assign the CPU to that process, and go to the beginning of the scheduler.

### Process’s queue movement path

1. The first executed process enters the **highest level queue (L0)**.
2. Processes in **ZOMBIE** state are removed from the queue.
3. After CPU allocation, if the process has not entered the ZOMBIE state and has not used up all of the time quantum of L0, it moves to the **end of the L0 queue**.
4. The process that used up all the time quantum in the L0 queue initializes the time quantum and **moves to the L1 queue**.
5. A process that has reached **ZOMBIE** status in the L1 queue is removed from the queue.
6. After CPU allocation, if the process has not entered the ZOMBIE state and has not used up all of the time quantum of L1, it moves to the **end of the L1 queue**.
7. The process that used up all the time quantum in the L1 queue initializes the time quantum and **moves to the L2 queue**.
8. A process that has reached **ZOMBIE** status in the L2 queue is removed from the queue.
9. If a process, after CPU allocation, has not entered the ZOMBIE state and has not exhausted its time quantum in L2, it remains in the L2 queue.
10. When a process uses up the time quantum of the L2 queue, it resets its time quantum and **decreases its priority by 1**.

## Time quantum

In this project, the term **'time quantum'** is used in various contexts, so I would like to clarify its meaning and usage.

### Timer Interrupt

The default scheduler in the xv6 operating system uses the **Round Robin (RR)** scheduling algorithm. In the default RR scheduler, the **time quantum** is set to **1 tick**, which is approximately ***10ms***. A **timer interrupt** is generated every **1 tick**, which changes the state of the currently running process from RUNNING to RUNNABLE, and the next process in line is executed.

For this project, the aim is to implement the **Multi-Level Feedback Queue (MLFQ)** scheduler based on the default RR scheduler in xv6. Therefore, all processes run in cycles with a **maximum CPU time allocation of 1 tick**.

### MLFQ time quantum

In this project, there are 3 queues, L0-L2, each with a different time quantum:

- Ln : 2n+4 ticks

The time quantum here refers to the **maximum number of times a process in a queue can receive CPU allocation**, which determines whether the process needs to be moved to the next queue. For example, if a process in the L0 queue has received CPU allocation 4 times, it exceeds the time quantum of the L0 queue, so it moves to the L1 queue. However, in L2, if the time quantum is fully consumed, the process's priority will decrease by 1 instead of moving to another queue.

### Process time quantum

The process's time quantum refers to **the number of times the process has been allocated CPU**. The process checks whether it has exceeded the time quantum of its queue by using its own time quantum.

## Queue

### Queue Specification

In this project, the MLFQ scheduler is implemented as a **3-level feedback queue**. It consists of three queues, L0 to L2, with lower numbers indicating higher priority.

L0 and L1 queues follow the basic Round-Robin policy, while the L2 queue follows priority scheduling.

### Queue Structure

![linked_list_mlfq drawio](https://user-images.githubusercontent.com/113894257/233838263-f416da5f-d80b-4935-b2b0-e067209695f9.png)


**Data structure representing each queue**

The queue is defined as a structure and implemented as a **linked list**. The structure includes a **lock** for queue synchronization, a **'head'** pointer that points to the beginning of the queue, a **'tail'** pointer that points to the end of the queue, a variable representing the **time quantum** of each queue, and the level of the queue. Linked list implementation is achieved by adding the **'next'** pointer to the 'proc' structure declared in proc.h.

### Enqueue & Dequeue

The `enqueue()` function is implemented to add a process to the end of the queue, while the `dequeue()` function is implemented to be able to remove a process from any part of the queue. To achieve this, the implementation is divided into two cases, depending on whether the process being removed is the head of the queue or not.

### Queue Lock

To protect the shared data in the queue, a lock is used to prevent race conditions that may occur when multiple processes try to write to the shared data simultaneously. Therefore, the queue lock is acquired and released before and after enqueueing and dequeueing operations to ensure mutual exclusion.

## L2 Queue : Priority Scheduling

The MLFQ scheduler in this project is implemented as a 3-level feedback queue, consisting of L0-L2, a total of three queues, where smaller numbers indicate higher priorities. L0 and L1 queues follow the default Round-Robin policy, while L2 queue uses priority scheduling.

The priority values range from 0 to 3, where lower values indicate higher priorities. Processes with the same priority are scheduled using **FCFS**. When a process in the L2 queue uses up all its time quantum, its priority value decreases by 1, and the time quantum is reset. If the priority value is 0, it is maintained at 0 without further decrease.

The priority of a process is set to 3 when it first runs. This is implemented by modifying the `allocproc()` function.

To schedule processes with the same priority using FCFS, the `scheduler()` function declares a ***flag variable*** to check if there are other processes with the same priority as the highest-priority process. This helps find the first process with the same priority among the same-priority processes and schedule it.

## System calls

### yield

The `yield()` system call is used to relinquish the processor to the next process. When `yield()` is called, the process releases the CPU and requests the scheduler to choose the next process. Even if the process could not complete its work for 1 tick at the moment `yield()` was called, the process's time quantum is defined as the number of times the process was allocated the CPU. Therefore, the process's time quantum increases.

### getLevel

This is a system call that returns the level of the queue to which the process belongs. It takes no arguments and returns the queue level of the currently executing process.

### setPriority

The `setPriority()` system call is designed to set the priority of a process by taking in the process ID (pid) and priority as arguments. It checks whether the pid of the process matches the input pid and then sets the priority accordingly. While this system call can be used to adjust the priority value in functions like `allocproc()`, `scheduler()`, and other system calls, it is expected that the overhead of calling the function may be high. As a result, `setPriority()` will not be used in these functions. 

### priorityBoosting

To prevent starvation, priority boosting is implemented. This system call adjusts all processes to the L0 queue and resets their priority values to 3 and time quantum to 0 **every time the global tick reaches 100 ticks**.

### schedulerLock & schedulerUnlock

The MLFQ scheduler may need to prioritize certain processes over others. The `schedulerLock()` system call takes a password as an argument to **'prove'** that the process has the right to be processed with higher priority. The `schedulerUnlock()` system call takes a password as an argument to **'release'** the process's eligibility for higher priority. Both system calls use my student ID as the password, and if the password is incorrect, the process is terminated.

If `schedulerLock()` is executed successfully, the global tick is initialized to 0 without any priority boosting. If `schedulerUnlock()` is executed successfully, it returns to the original MLFQ scheduler and the process is moved to the front of the L0 queue with a priority of 3, and the time quantum is reset. Moving the process to the front of the L0 queue is not implemented in the `enqueue()` function, so a separate code is written to insert the process at the front.

Also, when the global ticks reach 100 ticks, the process that called the `schedulerLock()` system call must go back to the MLFQ scheduler and move to the front of the L0 queue. This functionality is implemented in the `priorityBoosting()` system call, which is called every time the global tick reaches 100 ticks.

# Implement

→ All the code details are documented in the annotations.

## MLFQ Scheduler

### Add variables to the proc structure

```c
// Per-process state
struct proc {
...
	int queueLevel;              // The level of the queue to which the process belongs
  int priority;                // Process priority
  int timeQuantum;             // Process time quantum
  struct proc *next;           // Next process in the queue
  int scheduler_locked;        // Variable to keep track of scheduler lock
};
```

### Define a data structure to represent each queue

Define a structure that stores queues in ***proc.c**.* A lock is also defined for synchronization on the queue.

```c
struct queue {
	struct spinlock lock; // queue lock
  struct proc *head;    // head pointer of the queue
  struct proc *tail;    // tail pointer of the queue
  int time_quantum;     // time quantum value of the queue
	int level;            // queue level
};
```

Declare a global variable in ***proc.c*** to store the queue for each level using the above structure.

```c
struct queue L0;   // L0 queue
struct queue L1;   // L1 queue
struct queue L2;   // L3 queue
```

Create the `enqueue()` function in ***proc.c*** that only enqueues a process if its `queueLevel` ****is -1.

```c
// Enqueue a process to the tail of the queue
void enqueue(struct queue *q, struct proc *p) {
  if(p->queueLevel != -1){
    return;
  }
  acquire(&q->lock);
  p->next = 0; // set the next pointer of the process to null
  if(q->head == 0) { // if the queue is empty
    q->head = q->tail = p; // set both head and tail pointers to the process
  } else { // if the queue is not empty
    q->tail->next = p; // set the next pointer of the tail process to the process
    q->tail = p; // set the tail pointer to the process
  }
  p->queueLevel = q->level;
  release(&q->lock);
}
```

Create the `dequeue()` function in ***proc.c*** that only dequeues a process if its `queueLevel` and the queue’s `level` are the same.

```c
// Dequeue a process from the queue
void dequeue(struct queue *q, struct proc *p) {
  if(q->level != p->queueLevel){
    return;
  }
  acquire(&q->lock);
  if(q->head == p){ // if the process to be dequeued is at the head of the queue
    q->head = p->next; // move the head pointer to the next process
    if(q->head == 0) // if the queue is empty after dequeueing the process
      q->tail = 0; // set the tail pointer to NULL
    p->next = 0; // set the next pointer of the dequeued process to NULL
  }
  else{ // if the process to be dequeued is not at the head of the queue
    struct proc *prev_p = q->head; // start from the head of the queue
    while(prev_p->next != p) // find the process just before the process to be dequeued
      prev_p = prev_p->next;
    prev_p->next = p->next; // set the next pointer of the previous process to the next process
    if(q->tail == p) // if the process to be dequeued is at the tail of the queue
      q->tail = prev_p; // move the tail pointer to the previous process
    p->next = 0; // set the next pointer of the dequeued process to NULL
  }
  p->queueLevel = -1;
  release(&q->lock);
}
```

### Modify allocproc()

- Sets the time quantum and queue level when a process is first created or executed.

Set the time quantum of the first executed process to 0 and priority to 3.

```c
	p->queueLevel = -1; // initialize the queue level to -1
	p->timeQuantum = 0; // initialize the time quantum to 0
	p->priority = 3; // set the priority to 3
```

Put the process into the L0 queue.

```c
  enqueue(&L0, p);
```

### Modify scheduler()

Set the time quantum of each queue.

```c
	L0.level = 0;
  L1.level = 1;
  L2.level = 2;
	// Set the time quantum of the queue
  L0.time_quantum = 4;
  L1.time_quantum = 6;
  L2.time_quantum = 8;
```

Handling when there is a process that should always take precedence over processes scheduled by the MLFQ scheduler.

```c
		// If a process with scheduler_locked ==1 exists
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
      if(p->scheduler_locked == 1 && p->pid > 0) {
        //cprintf("schedulerlocked!\n");
        for(;;) {
          if(p->pid < 1 || p->scheduler_locked != 1) {
            goto mlfq;
          }

          c->proc = p;
          switchuvm(p);
          p->state = RUNNING;
          swtch(&(c->scheduler), p->context);
          switchkvm();

          c->proc = 0;
        }
      } 		
	  }
```

Scheduling **L0 queue**. **L1 queue** works the same way.

```c
if(L0.head != 0){ //scheduling L0 queue
      for(p = L0.head; p != 0; p = next_p){
        next_p = p->next;
        if(p->state != RUNNABLE || p->pid <= 0){
          continue;
        }
        // Run the process
        c->proc = p;
        switchuvm(p);
        p->state = RUNNING;
        p->timeQuantum++; //increase the process's timeQuantum
        swtch(&(c->scheduler), p->context);
        switchkvm();
        c->proc = 0;
      
        if (p->state == ZOMBIE){ // If the process finished
          dequeue(&L0, p); //remove the process from L0
        }
        // If process uses up its time quantum in L0
        else if(p->timeQuantum >= L0.time_quantum){
          p->timeQuantum = 0;
          dequeue(&L0, p); //remove the process from L0
          // Add process to L1 queue
          enqueue(&L1, p);
        }
        else{
          dequeue(&L0, p); //remove the process from L0
          enqueue(&L0, p);
        }
        goto end;
      }
    }
```

When scheduling the **L2 queue**, the scheduler first finds the process with the highest priority. If there are multiple processes with the same highest priority, it uses the `fsfs` flag to indicate this. The scheduler then finds the first process that was enqueued to achieve **FCFS** (First-Come, First-Served) when multiple processes have the same highest priority.

```c
if(L2.head != 0){ //scheduling L2 queue
      for(p = L2.head; p != 0; p = next_p){
        next_p = p->next;
        if(p->state != RUNNABLE || p->pid <= 0){
          continue;
        }

        // Find the process with the highest priority
        struct proc *max_p = p;
        int max_priority = p->priority;
        int fcfs = 0; // flag to indicate if multiple processes with same priority exist

        for(struct proc *temp = p->next; temp != 0; temp = temp->next){
          if(temp->priority < max_priority){
            max_p = temp;
            max_priority = temp->priority;
            fcfs = 0; // reset flag if new maximum priority process is found
          }
          else if(temp->priority == max_priority){
            fcfs = 1; // set flag if process with same priority is found
          }
        }
        // If multiple processes with same priority exist, run the first one that arrived
        if(fcfs){
          for(struct proc *temp = p; temp != 0; temp = temp->next){
            if(temp->priority == max_priority){
              max_p = temp;
              break;
            }
          }
        }

        // Run the chosen process
        p = max_p;

        c->proc = p;
        switchuvm(p);
        p->state = RUNNING;
        p->timeQuantum++;
        swtch(&(c->scheduler), p->context);
        switchkvm();
        c->proc = 0;

        // If the process finished
        if (p->state == ZOMBIE){
          dequeue(&L2, p); // remove the process from L2
        }
        // If process uses up its time quantum in L2
        else if(p->timeQuantum >= L2.time_quantum){
          if(p->priority>0 && p->priority<=3){
            p->priority--; //reduce priority
          }
          p->timeQuantum = 0; //reset time quantum
        }
        goto end;
      }
    }
```

## Implement required system calls

### yield()

- Give up the CPU for one scheduling round.

In xv6, `yield()` is defined in ***proc.c*** by default. Modify the existing `yield()` to implement the **MLFQ scheduler.**

```c
// Give up the CPU for one scheduling round.
void
yield(void)
{
  acquire(&ptable.lock);  //DOC: yieldlock
  struct proc *p = myproc();
  if(p == 0){
    cprintf("yield fail : no current running process!\n");
    exit();
  }
  p->state = RUNNABLE;
  sched();
  release(&ptable.lock);
}
```

### getLevel()

- Returns the level of the queue to which the process belongs.

Implement `getLevel()` function in ***proc.c.***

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

- Set the priority of the process of the corresponding pid.

Implement `setPriority()` function in ***proc.c.***

```c
//Set the priority of the process of the corresponding pid
void
setPriority(int pid, int priority)
{
  if(priority < 0 || priority > 3){ //checks whether the priority argument is within a valid range (0~3)
    cprintf("Invalid priority value: %d\n", priority);
    return; //the priority argument is invalid
  }

  struct proc *p; //declaring current and prarent process pointer

  acquire(&ptable.lock); //acquires lock to ensure that it has exclusive access to the process table

  //loop through all the processes in the process table
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid){ //checks if the pid of the current process matches the input pid
      p->priority = priority; //the priority of the process is set to the input priority
      release(&ptable.lock); //release lock
      return;
    }
  }

  release(&ptable.lock); //release lock if process with the specified pid was not found
}
```

### priorityBoosting()

- Implement priority boosting to prevent starvation.

Implement `priorityBoosting()` function in ***proc.c.*** It includes code to move the currently running process to the front of the L0 queue of the MLFQ scheduler if the process has acquired the **scheduler lock**. This was added because the condition for a process to return to the MLFQ scheduler after calling the `schedulerLock()` system call is when the global tick reaches 100 ticks, which is the same condition for priority boosting. Therefore, the code for this functionality was combined in the `priorityBoosting()` function.

```c
//Implement priority boosting to prevent starvation
void
priorityBoosting(void)
{
  struct proc *p; //declaring a pointer

  acquire(&ptable.lock);

  // If the current process held the scheduler lock, it returns to the MLFQ scheduler
  p = myproc();
  if(p != 0 && p->scheduler_locked == 1){
    p->scheduler_locked = 0;

    // Move to the front of L0 queue
    acquire(&L0.lock); // acquire the lock to access the L0 queue.
    if(L0.head == 0) { // if the queue is empty
      L0.head = L0.tail = p; // set both head and tail pointers to the process
      p->next = 0; // set the next pointer of the process to null
    } else { // if the queue is not empty
      p->next = L0.head; // set the next pointer of the process to the current head of L0 queue,
      L0.head = p; // and set the head pointer of L0 queue to the process.
    }
    p->queueLevel = 0;
    release(&L0.lock);
  }

  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->queueLevel == 1){
      // Remove from L1
      dequeue(&L1, p);
      // Move to L0
      enqueue(&L0, p);
    }
    if(p->queueLevel == 2){
      // Remove from L2
      dequeue(&L2, p);
      // Move to L0
      enqueue(&L0, p);
    }
    p->priority = 3; // reset priority of all processes to 3
    p->timeQuantum = 0; // the time quantum of all processes is initialized
  }

  release(&ptable.lock);
}
```

In ***trap.c***, add code that calls `priorityBoosting()` whenever the ***global tick*** reaches **100 ticks**

```c
if(ticks >= 100){
        // Calls priorityBoosting() whenever the global tick reaches 100 ticks
        priorityBoosting();
        ticks = 0;
      }
```

### schedulerLock()

- Ensure that the process is scheduled with priority.

Implement `schedulerLock()` function in ***proc.c.***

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

  struct proc *tmp;

  if(p->scheduler_locked != 1){
    acquire(&ptable.lock); //acquire lock
    /*check if a process holding the scheduler lock already exists*/
    for(tmp = ptable.proc; tmp < &ptable.proc[NPROC]; tmp++){
      if(tmp != p && tmp->scheduler_locked == 1 && tmp->pid > 0){
        cprintf("A process holding the scheduler lock already exists!\n");
        exit();
      }
    }
    p->scheduler_locked = 1; //set scheduler lock to true
    release(&ptable.lock); //release lock
  }

  yield();
}
```

### schedulerUnlock()

- Stops the process from being scheduled with priority.

Implement `schedulerUnlock()` function in ***proc.c.***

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

  acquire(&ptable.lock);
  p->scheduler_locked = 0; //set scheduler lock to false

  if(p->queueLevel == 0){
    dequeue(&L0, p);
  }
  else if(p->queueLevel == 1){
    dequeue(&L1, p);
  }
  else if(p->queueLevel == 2){
    dequeue(&L2, p);
  }
  // Move to the front of L0 queue
  acquire(&L0.lock); // acquire the lock to access the L0 queue.
  if(L0.head == 0) { // if the queue is empty
    L0.head = L0.tail = p; // set both head and tail pointers to the process
    p->next = 0; // set the next pointer of the process to null
  } else { // if the queue is not empty
    p->next = L0.head; // set the next pointer of the process to the current head of L0 queue,
    L0.head = p; // and set the head pointer of L0 queue to the process.
  }
  p->queueLevel = 0;
  release(&L0.lock);
  
  p->priority = 3;
  p->timeQuantum = 0; //reset time quantum
  release(&ptable.lock);
}
```

### Common : Add system calls

1. Declare the functions in ***defs.h.***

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

2. Implement a wrapper function to call the function in ***sysproc.c.***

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

***sys_priorityBoosting***

```c
void
sys_priorityBoosting(void)
{
  priorityBoosting();
}
```

***sys_setPriority***

- retrieves an integer argument from user space, and passes it to the **`setPriority()`** function.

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

***sys_schedulerLock***

- retrieves an integer argument from user space, and passes it to the **`schedulerLock()`** function.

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

- retrieves an integer argument from user space, and passes it to the **`schedulerUnlock()`** function.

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

3. Register the new system call in ***syscall.h*** and ***syscall.c.***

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
extern int sys_yield(void);
extern int sys_getLevel(void);
extern int sys_setPriority(void);
extern int sys_priorityBoosting(void);
extern int sys_schedulerLock(void);
extern int sys_schedulerUnlock(void);
...
[SYS_yield ]            sys_yield,
[SYS_getLevel]          sys_getLevel,
[SYS_setPriority]       sys_setPriority,
[SYS_priorityBoosting]  sys_priorityBoosting,
[SYS_schedulerLock]     sys_schedulerLock,
[SYS_schedulerUnlock]   sys_schedulerUnlock,
```

4. Declare the function in ***user.h.***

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

5. Add a new macro in ***usys.S.***

```c
SYSCALL(yield)
SYSCALL(getLevel)
SYSCALL(setPriority)
SYSCALL(priorityBoosting)
SYSCALL(schedulerLock)
SYSCALL(schedulerUnlock)
```

### Iterrupt implementation

1. Define trapno value in ***traps.h.***

```c
#define T_LOCK        129   // call schedulerLock()
#define T_UNLOCK      130   // call schedulerUnlock()
```

2. In ***trap.c***, add a part that handles interrupts 129 and 130.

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

3. IDT table initialization in ***trap.c.***

```c
void
tvinit(void)
{
...
	SETGATE(idt[T_LOCK], 1, SEG_KCODE<<3, vectors[T_USERCALL], DPL_USER); // 129 interrupt
  SETGATE(idt[T_UNLOCK], 1, SEG_KCODE<<3, vectors[T_USERCALL], DPL_USER); // 130 interrupt
```

# Result

**Execution environment : Macbook Pro, M1, 2020 - macOS Ventura 13.3**

To test with the assumption that there is only one CPU, modify the number of CPUs in the ***Makefile***.

```bash
ifndef CPUS
CPUS := 1
```

exectution process 1 : Enter the following command in the ***xv6-public*** folder.

```bash
make
make fs.img
./bootxv6.sh
```

exectution process 2 : If xv6 boots normally, run ***mlfq_test*** user program.

```bash
$ mlfq_test
```

## Execution Result

<img width="152" alt="tes1_result" src="https://user-images.githubusercontent.com/113894257/233838276-c16f27ba-950b-48ec-a6cb-41ce75a2eb02.png">

<img width="156" alt="tes2_result" src="https://user-images.githubusercontent.com/113894257/233838291-b1e973e2-9b36-419e-9ce2-ea1863d5e410.png">

<img width="154" alt="tes3_result" src="https://user-images.githubusercontent.com/113894257/233838296-9fecbee2-b117-4563-9f1b-ff24b8317542.png">

<img width="198" alt="tes4_result" src="https://user-images.githubusercontent.com/113894257/233838304-7e9fd55c-5386-488a-8c18-ec7bd745e63a.png">


## Test 1: MLFQ scheduler

This is the default mlfq scheduler behavior. You can check that the process moves between each queue and operates normally.

## Test2: priority

A process with a higher pid has a **higher priority**. As can be observed from the execution results, processes with higher priorities are scheduled faster in L2 and thus finish earlier. This confirms that the `setPriority()` system call and priority scheduling in the L2 queue of the MLFQ scheduler are functioning correctly.

## Test3: yield

When a process is allocated a CPU and `yield()` is called, the process releases the CPU and asks the scheduler to select the next process. At this time, the execution time of this process may not be **1 tick**. However, according to my implementation of mlfq scheduler, the **time quantum** of a process is defined as the number of times CPU is allocated. Therefore, even if `yield()` is called and is not executed as much as **1 tick**, the **time quantum** of the process increases by 1. Accordingly, if `yield()` continues to occur, the process will be moved to a lower priority queue in a short time. This can be seen in the above execution result. Compared to *test 1,* the execution ratio of L0 and L1 in *test3* is very low.

## Test4: schedulerLock

In *test 4*, the `schedulerLock()` function was applied only to **process 19**, which was the last process. The test results showed an increase in the scheduling frequency of process 19 in the L0 queue compared to the default setting. This was because the process that called the `schedulerLock()` function moved to the front of the L0 queue after finishing CPU monopolization, or because it acquired the scheduler lock while in the L0 queue. Either way, it confirms that the `schedulerLock()` function is working properly. However, process 19 did not finish first despite monopolizing the CPU because `schedulerLock()` returns the process to the MLFQ scheduler when the global tick reaches 100 ticks. If you want to monopolize the CPU more effectively, you should remove the condition that returns the process to the original scheduler when the global tick reaches 100 ticks.

# Trouble shooting

## Trap 14 : page fault

When booting xv6, **trap 14** occurred due to a page fault. A page fault is an exception that occurs when a program tries to access a virtual memory address that points to an unallocated page. In this case, the trap occurred during the process of moving a queue in the scheduler, and it was caused by a synchronization issue in the queue due to priority boosting.

<img width="703" alt="%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-04-20_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_7 59 53" src="https://user-images.githubusercontent.com/113894257/233838316-31de73b2-ca03-4ab5-ba9a-801b829933c7.png">


## Resolution

To resolve this issue, I added conditions to the `enqueue()` and `dequeue()` functions. `enqueue()` only operates when the process's `queueLevel` is -1, and `dequeue()` only operates when the `level` of the queue matches the process's `queueLevel`. To implement this, I added code to `allocproc()` to initialize the process's `queueLevel` to -1 before the first enqueue is performed.

## Docker : image may have poor performance or fail if run via emulation

The mlfq_test program suddenly stopped running without any apparent reason. Upon checking the Docker app, a warning message was found as shown below:

<img width="729" alt="trouble_shooting_3" src="https://user-images.githubusercontent.com/113894257/233838333-8e11692f-239b-4141-af0a-bb3168969f04.png">

This warning message indicates that amd64 images may have poor performance or even crashing behavior when run via emulation. This is a known issue with Docker + qemu on Apple Silicon chips.

There are some solutions to this problem, such as using a Docker version that can run natively on Apple Silicon or setting up a local environment that can be directly run on the M1 chip instead of Docker. However, changing the entire environment may be too burdensome, so these solutions were not attempted.

As a temporary solution, restarting Docker several times eventually allowed the project to run again. However, a fundamental solution to this problem could not be found.
