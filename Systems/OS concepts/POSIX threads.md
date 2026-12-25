The most popular threading standard used with C is POSIX Threads or Pthreads defined in the following header :

```
#include <pthread.h>
```

And to compile that we will need the `-l` option :

```
gcc -g -O2 -o array array.c -lpthread
```

## Creating threads
The `Pthread` function that creates threads is called `pthread_create` :

```
pthread_t make_thread(void *(*entry)(void *), Shared *shared)
{
	int n;
	pthread_t thread;
	
	n = pthread_create(&thread, NULL, entry, (void *)shared);
	if (n != 0) {
		fprintf(stderr, "pthread_create failed: %s\n", strerror(n));
		exit(-1);
	}
	return thread;
}
```

Note : `make_thread` is a wrapper for the function `pthread_create` so it makes it easier to use and provide error checking.

The return type from `pthread_create` is `pthread_t`, which you can think of as an id or “handle” for the new thread.

- The second parameter `Shared` is a structure

I defined to contain values shared between threads :

```
typedef struct {
	int counter;
} Shared;

Shared *make_shared()
{
	Shared *shared = check_malloc(sizeof (Shared));
	shared->counter = 0;
	return shared;
}
```

`make_shared` allocates space for a `Shared` structure and initializes the contents.

- The first parameter is a pointer to a function that takes a void pointer and returns a void pointer.

the purpose of this parameter is to specify the function where the execution of the new thread will begin. By convention, this function is named entry:

```
void *entry(void *arg)
{
	Shared *shared = (Shared *) arg;
	child_code(shared);
	pthread_exit(NULL);
}
```

The parameter of entry has to be declared as a void pointer, but in this program we know that it is really a pointer to a Shared structure, so we can typecast it accordingly and then pass it along to `child_code`, which does the real work.

```
void child_code(Shared *shared)
{
	printf("counter = %d\n", shared->counter);
	shared->counter++;
}
```

child_code prints the value of the shared counter and increments it.

When child code returns, entry invokes `pthread_exit` which can be used to pass a value to the thread that joins with this thread. In this case, the child has nothing to say, so we pass NULL.

Finally, here is the code that creates the child threads:

```
	int i;
	pthread_t child[NUM_CHILDREN];
	Shared *shared = make_shared();
	for (i=0; i<NUM_CHILDREN; i++) {
		child[i] = make_thread(entry, shared);
}
```

`NUM_CHILDREN` is a compile-time constant that determines the number of `child` threads. child is an array of thread handles.
## Joining threads
When one thread wants to wait for another thread to complete, it invokes `pthread_join`. Here is my wrapper for `pthread_join`:

```
void join_thread(pthread_t thread)
{
	int ret = pthread_join(thread, NULL);
	if (ret != 0) {
		fprintf(stderr, "pthread_join failed: %s\n", strerror(ret)); // pthread functions return the error, they do not set errno
		exit(-1);
	}
}
```

Any thread can join any other thread, but in the most common pattern the parent thread creates and joins all child threads. Continuing the example from the previous section, here’s the code that waits on the children:

```
for (i=0; i<NUM_CHILDREN; i++) {
	join_thread(child[i]);
}
```

This loops waits for the children one at a time in the order they were created.
## Synchro Errors
After compilation we see that the results are not consistent.

```
counter = 0
counter = 0
counter = 1
counter = 0
counter = 3
```

The problem with the previous program is that the children access the shared variable, counter, without synchronization, so several threads can read the same value of counter before any threads increment it.

Each time you run the program, threads might be interrupted at different points, or the scheduler might choose different threads to run, so the sequence of events, and the results, will be different.

To impose some order we could use `mutex` which is an object that guarantees “mutual exclusion” for a block of code; that is, only one thread can execute the block at a time.

## Mutex
Here’s a version of child_code that uses a mutex to synchronize threads:
```
void child_code(Shared *shared)
{
	mutex_lock(shared->mutex);
	printf("counter = %d\n", shared->counter);
	shared->counter++;
	mutex_unlock(shared->mutex);
}
```

Before any thread can access counter, it has to “lock” the `mutex`, which has the effect of barring all other threads. Suppose Thread A has locked the `mutex` and is in the middle of child_code. If Thread B arrives and executes `mutex_lock`, it blocks. When Thread A is done, it executes `mutex_unlock`, which allows Thread B to proceed.

In order for this solution to work, I have to add the Mutex to the Shared struct:

```
typedef struct {
	int counter;
	Mutex *mutex;
} Shared;
```

And initialize it in make_shared
```
Shared *make_shared()
{
	Shared *shared = check_malloc(sizeof(Shared));
	shared->counter = 0;
	shared->mutex = make_mutex();
	//-- this line is new
	return shared;
}
```

My definition of `Mutex` is a wrapper for a type called `pthread_mutex_t`, which is defined in the `POSIX` threads API.

To create a POSIX mutex, you have to allocate space for a `pthread_mutex_t` type and then call `pthread_mutex_init`.

One of the problems with this API is that `pthread_mutex_t` behaves like a structure, so if you pass it as an argument, it makes a copy, which makes the mutex behave incorrectly. To avoid that, you have to pass `pthread_mutex_t` by address.

```
#include <pthread.h>

typedef pthread_mutex_t Mutex;

// Then it defines make_mutex, which allocates space and initializes the mutex:

Mutex *make_mutex()
{
	Mutex *mutex = check_malloc(sizeof(Mutex));
	int n = pthread_mutex_init(mutex, NULL);
	if (n != 0) perror_exit("make_lock failed");
	return mutex;
}
```

The return value is a pointer, which you can pass around as an argument without causing unwanted copying.

The functions to lock and unlock the mutex are simple wrappers for POSIX functions:

```
void mutex_lock(Mutex *mutex)
{
	int n = pthread_mutex_lock(mutex);
	if (n != 0) perror_exit("lock failed");
}

void mutex_unlock(Mutex *mutex)
{
	int n = pthread_mutex_unlock(mutex);
	if (n != 0) perror_exit("unlock failed");
}
```

the code can be found at [counter](../../Files/Code/ThinkOS/counter/counter.c) and [counter_mutex](../../Files/Code/ThinkOS/counter/counter_mutex.c).

## Synchronization guide

### Mastering POSIX Threads and Synchronization: A Developer's Guide

As a senior developer, you quickly learn that writing multithreaded code is easy, but writing _correct_ multithreaded code is a disciplined art. This guide moves beyond basic syntax to explore the mechanics of the POSIX Threads (Pthreads) library and the fundamental synchronization primitives required to prevent non-deterministic chaos in systems programming.

--------------------------------------------------------------------------------

##### 1. Introduction to the Multithreaded Model

In the standard process model, a process has a single "thread of execution." In a multithreaded model, a single process contains multiple execution sequences running concurrently within the same virtual address space.

Threads share the process's resources—specifically the Text, Global, and Heap segments—but maintain private hardware states. While a thread _could_ technically access another thread’s stack if it possessed a pointer to it, doing so is an invitation to undefined behavior. We treat stacks as private to ensure the integrity of local function calls.

###### Shared Memory Model

```text
PROCESS VIRTUAL ADDRESS SPACE
+-------------------------------------------------------------+
| SHARED SEGMENTS (Common to all threads)                     |
|                                                             |
| [ Text Segment ]    -> Machine instructions (Read-Only)     |
| [ Static Segment ]  -> Immutable values (String literals)   |
| [ Global Segment ]  -> Mutable global & static variables    |
| [ Heap Segment ]    -> Dynamic memory (malloc/free)         |
+-------------------------------------------------------------+
| PRIVATE SEGMENTS (Logical isolation per thread)             |
|                                                             |
|  THREAD A               THREAD B               THREAD C     |
|  +--------------+       +--------------+       +----------+ |
|  | Stack        |       | Stack        |       | Stack    | |
|  | Regs / PC    |       | Regs / PC    |       | Regs / PC| |
|  | HW State     |       | HW State     |       | HW State | |
|  +--------------+       +--------------+       +----------+ |
+-------------------------------------------------------------+
```

--------------------------------------------------------------------------------

##### 2. Basic Thread Management in C

The Pthreads library is the standard for UNIX-based concurrency. Unlike standard C library functions, Pthread functions do not set `errno`. Instead, they return an error code directly. A professional implementation must check these return codes using `strerror()` or explicit logging to `stderr`.

###### Passing Data via the Shared Structure

To pass data to a child thread, we encapsulate it in a `Shared` structure. This ensures the thread's entry function has access to the necessary pointers and state.

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    int counter;
} Shared;

// Professional wrapper for thread creation
pthread_t make_thread(void *(*entry)(void *), Shared *shared) {
    pthread_t thread;
    int n = pthread_create(&thread, NULL, entry, (void *)shared);
    if (n != 0) {
        fprintf(stderr, "pthread_create failed: %s\n", strerror(n));
        exit(-1);
    }
    return thread;
}

void join_thread(pthread_t thread) {
    int n = pthread_join(thread, NULL);
    if (n != 0) {
        fprintf(stderr, "pthread_join failed: %s\n", strerror(n));
        exit(-1);
    }
}

void *entry(void *arg) {
    Shared *shared = (Shared *)arg;
    printf("Child thread: counter is %d\n", shared->counter);
    pthread_exit(NULL);
}

int main() {
    Shared *shared = malloc(sizeof(Shared));
    shared->counter = 42;

    pthread_t child = make_thread(entry, shared);
    join_thread(child);
    
    free(shared);
    return 0;
}
```

--------------------------------------------------------------------------------

##### 3. Identifying Synchronization Errors (Race Conditions)

When multiple threads access mutable shared variables without synchronization, the result is non-deterministic. This occurs because the increment operation (`counter++`) is not atomic; it involves a read, an increment, and a write.

###### The "Lost Update" Sequence

Consider two threads attempting to increment a counter at the same time:

|   |   |   |   |
|---|---|---|---|
|Event|Child A|Child B|Shared Counter|
|1|Reads 0||0|
|2||Reads 0|0|
|3|Increments (Local: 1)||0|
|4|Writes 1||1|
|5||Increments (Local: 1)|1|
|6||Writes 1|**1 (ERROR)**|

**The Takeaway:** Any block of code where a race condition can occur is a **Critical Section**. To ensure correctness, we must enforce **Mutual Exclusion**, ensuring only one thread can execute a critical section at any given time.

--------------------------------------------------------------------------------

##### 4. Implementing Mutual Exclusion with Mutexes

A `Mutex` (Mutual Exclusion object) is a synchronization primitive that acts as a lock. **Warning:** Always pass `pthread_mutex_t` by pointer. Copying a mutex by value is a catastrophic error that results in undefined behavior.

###### Mutex Wrappers

```c
typedef pthread_mutex_t Mutex;

void mutex_lock(Mutex *mutex) {
    int n = pthread_mutex_lock(mutex);
    if (n != 0) {
        fprintf(stderr, "mutex_lock failed: %s\n", strerror(n));
        exit(-1);
    }
}

void mutex_unlock(Mutex *mutex) {
    int n = pthread_mutex_unlock(mutex);
    if (n != 0) {
        fprintf(stderr, "mutex_unlock failed: %s\n", strerror(n));
        exit(-1);
    }
}
```

###### Protecting the Critical Section

```c
void increment_safe(Shared *shared, Mutex *mutex) {
    mutex_lock(mutex);
    shared->counter++; // Critical Section protected
    mutex_unlock(mutex);
}
```

--------------------------------------------------------------------------------

##### 5. Advanced Synchronization: The Producer-Consumer Problem

The Producer-Consumer pattern uses a "Work Queue" to decouple threads. However, a thread-safe queue requires more than just a mutex; it needs to handle "Blocking" behavior (e.g., stopping a consumer when the queue is empty).

###### The Thread-Safe Queue Struct

```c
typedef struct {
    int *array;
    int length;
    int next_in;
    int next_out;
    pthread_mutex_t *mutex;
    pthread_cond_t *nonempty;
    pthread_cond_t *nonfull;
} Queue;
```

###### Synchronization Flow

1. **Producer:** Lock Mutex -> Push data -> Signal `nonempty` -> Unlock Mutex.
2. **Consumer:** Lock Mutex -> Wait on `nonempty` (blocks if empty) -> Pop data -> Signal `nonfull` -> Unlock Mutex.

--------------------------------------------------------------------------------

##### 6. Orchestration with Condition Variables

A Condition Variable (`Cond`) allows a thread to block until a specific state is reached. The function `pthread_cond_wait` does three things (steps 1 and 2 are atomic):

1. **Unlocks** the mutex.
2. **Blocks** the thread.
3. **Relocks** the mutex after waking up, before it returns.

###### Thread-Safe Queue Logic

```c
void queue_push(Queue *queue, int item) {
    mutex_lock(queue->mutex);
    while (queue_full(queue)) {
        pthread_cond_wait(queue->nonfull, queue->mutex);
    }
    queue->array[queue->next_in] = item;
    queue->next_in = (queue->next_in + 1) % queue->length;
    mutex_unlock(queue->mutex);
    pthread_cond_signal(queue->nonempty); // Signal after unlock to avoid immediate block
}

int queue_pop(Queue *queue) {
    mutex_lock(queue->mutex);
    while (queue_empty(queue)) {
        pthread_cond_wait(queue->nonempty, queue->mutex);
    }
    int item = queue->array[queue->next_out];
    queue->next_out = (queue->next_out + 1) % queue->length;
    mutex_unlock(queue->mutex);
    pthread_cond_signal(queue->nonfull);
    return item;
}
```

**Mesa Semantics:** We use a `while` loop instead of an `if` because signals are merely hints. A thread might wake up due to a **spurious wakeup** or an **intercepted signal** (where another thread consumes the item before the awakened thread re-acquires the mutex).

--------------------------------------------------------------------------------

##### 7. Synchronization using POSIX Semaphores

A Semaphore (`sem_t`) is an integer-based primitive. `wait` decrements the value (blocking if it is 0), and `signal` (or `post`) increments it.

###### The 3-Semaphore Solution

This elegant solution manages the queue state without explicit condition checks in the application code.

```c
// Setup
// mutex = 1 (Binary semaphore for mutual exclusion)
// items = 0 (Counts available items)
// spaces = capacity (Counts available slots)

void queue_push_sem(Queue *queue, int item) {
    sem_wait(queue->spaces); // Decrement spaces
    sem_wait(queue->mutex);  // Lock
    queue->array[queue->next_in] = item;
    queue->next_in = (queue->next_in + 1) % queue->length;
    sem_post(queue->mutex);  // Unlock
    sem_post(queue->items);  // Increment items
}

int queue_pop_sem(Queue *queue) {
    sem_wait(queue->items);  // Decrement items (blocks if 0)
    sem_wait(queue->mutex);  // Lock
    int item = queue->array[queue->next_out];
    queue->next_out = (queue->next_out + 1) % queue->length;
    sem_post(queue->mutex);  // Unlock
    sem_post(queue->spaces); // Increment spaces
    return item;
}
```

--------------------------------------------------------------------------------

##### 8. Deep Dive: Building Semaphores from Primitives

We can implement a semaphore using only a mutex and a condition variable. However, to ensure **Property 3** (preventing a signaling thread from "stealing" its own signal before a waiter can wake up), we use a `wakeups` counter and a `do...while` loop.

###### Custom Semaphore Implementation

```c
typedef struct {
    int value;
    int wakeups;
    Mutex *mutex;
    Cond *cond;
} CustomSemaphore;

void semaphore_wait(CustomSemaphore *sem) {
    mutex_lock(sem->mutex);
    sem->value--;
    if (sem->value < 0) {
        do {
            pthread_cond_wait(sem->cond, sem->mutex);
        } while (sem->wakeups < 1);
        sem->wakeups--;
    }
    mutex_unlock(sem->mutex);
}

void semaphore_signal(CustomSemaphore *sem) {
    mutex_lock(sem->mutex);
    sem->value++;
    if (sem->value <= 0) {
        sem->wakeups++;
        pthread_cond_signal(sem->cond);
    }
    mutex_unlock(sem->mutex);
}
```

The `do...while` loop is mandatory here. If we used a standard `while`, a thread could signal, unlock the mutex, then immediately re-lock the mutex and decrement `wakeups` itself. The `do...while` ensures that a thread that was specifically waiting on the condition variable is the one that consumes the wakeup.

--------------------------------------------------------------------------------

##### 9. Technical Reference Summary

|   |   |   |
|---|---|---|
|POSIX Function|Wrapper Function|Purpose|
|`pthread_create`|`make_thread`|Spawns a new thread|
|`pthread_join`|`join_thread`|Waits for a thread to exit|
|`pthread_mutex_init`|`make_mutex`|Initializes a lock|
|`pthread_mutex_lock`|`mutex_lock`|Blocks until lock is acquired|
|`pthread_cond_wait`|`cond_wait`|Unlocks/Blocks/Relocks|
|`sem_init`|`make_semaphore`|Sets initial semaphore value|
|`sem_wait`|`semaphore_wait`|Decrements or blocks|
|`sem_post`|`semaphore_signal`|Increments and wakes waiter|

###### Compilation

To compile multithreaded C programs, you must link the Pthread library and should always enable all warnings to catch synchronization logic errors early.

**Command:** `gcc -Wall -O2 -o my_program my_program.c -lpthread`

**Headers:**

- `<pthread.h>`: Core threading and mutexes.
- `<semaphore.h>`: POSIX semaphores.
- `<string.h>`: For `strerror()` error reporting.
