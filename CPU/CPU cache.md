Most of the time the execution of the CPU is slowed down because of the RAM speed to fetch data, so caching has been invented to fetch data with more speed. the Cache is a fast memory located on a chip close to the CPU.

Actually, current computers typically have several levels of cache: the Level 1 cache, which is the smallest and fastest, is around 32–64 KiB per core with access times near 1 ns; the Level 2 cache (about 1–2 MiB) might have access times near 4 ns, and the Level 3 might take 16 ns.

When the CPU loads a value from memory, it stores a copy in the cache. If the same value is loaded again, the CPU gets the cached copy and doesn’t have to wait for memory. But this copy is not eternal, when new data get fetched old copies are wiped out to make space.

From a performance perspective, a program's cache behavior matters greatly. The program needs to access memory in a calculated way. If the program makes better use of cache than RAM — for example, by fetching data such that when it reads one part of RAM, that data gets cached along with its surrounding bytes, and the program continues using that cached data for subsequent operations — then it avoids costly round trips to main memory. This principle, known as **cache locality**, can significantly boost performance by keeping frequently accessed data close to the CPU, reducing latency and improving overall execution speed.

The cache “hit rate”, h, is the fraction of memory accesses that find data in cache; the “miss rate”, m, is the fraction of memory accesses that have to go to memory.
#### Locality

example from the book : As an example, suppose the block size is 64 B; you read a string with length 64, and the first byte of the string happens to fall at the beginning of a block. When you load the first byte, you incur a miss penalty, but after that the rest of the string will be in cache. After reading the whole string, the hit rate will be 63/64, about 98%. If the string spans two blocks, you would incur 2 miss penalties. But even then the hit rate would be 62/64, or almost 97%. If you then read the same string again, the hit rate would be 100%.

On the other hand, if the program jumps around unpredictably, reading data from scattered locations in memory, and seldom accessing the same location twice, cache performance would be poor. The tendency of a program to use the same data more than once is called “temporal locality”. The tendency to use data in nearby locations is called “spatial locality”.
#### Measuring the cache perf

```c
/******************************************************************
 *                CACHE project                                   *
 *                                                                *
 * Using this program, on as many different kinds of computers as *
 * possible, investigate these cache parameters:                  *
 *      -- total cache size                                       *
 *      -- cache width                                            *
 *      -- cache replacement policy                               *
 ******************************************************************/

/* I got this program from Brian Harvey, who teaches CS61C at
   Berkeley.  He didn't put a copyright on it, but he should
   at least get credit for it.  Thanks, Brian! */

#include <stdio.h>
#include <unistd.h>
#include <sys/times.h>
#include <sys/types.h>
#include <time.h>

#define CACHE_MIN (32*1024) /* smallest cache */
#define CACHE_MAX (32*1024*1024) /* largest cache */
#define SAMPLE 10 /* to get a larger time sample */

int x[CACHE_MAX]; /* array going to stride through */
long clk_tck;
 
double get_seconds() { /* routine to read time */
    struct tms rusage;
    times(&rusage); /* UNIX utility: time in clock ticks */
    return (double) (rusage.tms_utime)/clk_tck;
}

int main() {
    int register i, index, stride, limit, temp;
    int steps, tsteps, csize;
    double sec0, sec; /* timing variables */

    clk_tck = sysconf(_SC_CLK_TCK);
 
    for (csize=CACHE_MIN; csize <= CACHE_MAX; csize=csize*2) 
	for (stride=1; stride <= csize/2; stride=stride*2) {
	    sec = 0; /* initialize timer */
	    limit = csize-stride+1; /* cache size this loop */
     
	    steps = 0;
	    do { /* repeat until collect 1 second */
		sec0 = get_seconds(); /* start timer */
		for (i=SAMPLE*stride;i!=0;i=i-1) /* larger sample */
		    for (index=0; index < limit; index=index+stride) 
		        x[index] = x[index] + 1; /* cache access */
		steps = steps + 1; /* count while loop iterations */
		sec = sec + (get_seconds() - sec0);/* end timer */
	    } while (sec < 1.0); /* until collect 1 second */
     
	    /* Repeat empty loop to loop subtract overhead */
	    tsteps = 0; /* used to match no. while iterations */
	    do { /* repeat until same no. iterations as above */
		sec0 = get_seconds(); /* start timer */
		for (i=SAMPLE*stride;i!=0;i=i-1) /* larger sample */
		    for (index=0; index < limit; index=index+stride) 
		        temp = temp + index; /* dummy code */
		tsteps = tsteps + 1; /* count while iterations */
		sec = sec - (get_seconds() - sec0);/* - overhead */
	    } while (tsteps<steps); /* until = no. iterations */
     
	    printf("Size: %7ld Stride: %7ld read+write: %4.4lf ns\n",
	       csize*sizeof(int), stride*sizeof(int),
	       (double) sec*1e9/(steps*SAMPLE*stride*((limit-1)/stride+1)));
	}; /* end of both outer for loops */
}
```

## Cache-friendly code

When accessing memory the CPU fetches more data from the area where the intended data is fetched this all is stored into the cache of the CPU that is much faster than RAM.

When accessing memory this parameter is important to take into consideration looking at this program : 

```
#include <stdio.h>
#include <time.h>
#include <stdlib.h>

typedef struct {
  int rows, col;
  float* data;
} matrix;

#define SIZE 3000

float sum1(matrix *a){
  float sum = 0.0f;

  for (int rows = 0; rows < a->rows; rows++){
    for (int columns = 0; columns < a->col; columns++){
      sum += a->data[columns + rows * a->col];
    }
  }
  return sum;
}

float sum2(matrix *a){
  float sum = 0.0f;

  for (int columns = 0; columns < a->col; columns++){
    for (int rows = 0; rows < a->rows; rows++){
      sum += a->data[columns + rows * a->col];
    }
  }
  return sum;
}

int main(){
  matrix a = {SIZE, SIZE};
  a.data = (float*)malloc(SIZE * SIZE * sizeof(float));

  for (int i = 0; i < SIZE * SIZE; i++){
    a.data[i] = (float)rand() / (float)RAND_MAX;
  }

  clock_t t1 = clock();
  for (int i = 0; i < 100; i++) sum1(&a);
  printf("sum1 (friendly):   %.3fs\n", (double)(clock()-t1)/CLOCKS_PER_SEC);

  clock_t t2 = clock();
  for (int i = 0; i < 100; i++) sum2(&a);
  printf("sum2 (unfriendly): %.3fs\n", (double)(clock()-t2)/CLOCKS_PER_SEC);

  free(a.data);
  return 0;
}
```

there we have two functions that accesses a matrix in memory in 2 different way, the first one accesses it by rows and the other by columns (recall that matrices are stored linearly in memory). when accessing it by rows the functions access memory in order, so it encounters fewer cache misses since the data it try to fetches is almost always in the cache, but in the case of `sum2` it accesses memory a bit out of order it does some jumps so it encounter every time a cache miss the cache fetched from memory is not used.

After running this program we can see the differences :
![](../Files/Attachments/Pasted%20image%2020260412150146.png)
