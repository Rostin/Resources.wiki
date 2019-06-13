# List of useful tricks:

* * `asm volatile("" : : "r,m"(my_var) : "memory");` replace my_var with your variable to avoid compiler optimization

* * 1. grep -rnw . -e "text"