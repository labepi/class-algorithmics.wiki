# Performance Measure

```c
#include <sys/time.h>
#include <unistd.h>

int main(int argc, char **argv)
{
    struct timeval a, b;

    gettimeofday(&b, NULL);
    sleep(1);
    gettimeofday(&a, NULL);

    return 0;
}
```

```c
SYNOPSIS
       #include <sys/time.h>

       int gettimeofday(struct timeval *tv, struct timezone *tz);
```

```c
struct timeval
{
    time_t      tv_sec;     /* seconds */
    suseconds_t tv_usec;    /* microseconds */
};
```

```c
int search(int *v, unsigned int n, int k)
{
    while (n-- > 0)
    {
        if (v[n] == k)
            return n;
    }
    return -1;
}

int main(int argc, char **argv)
{
    for ()
    return 0;
}
```
