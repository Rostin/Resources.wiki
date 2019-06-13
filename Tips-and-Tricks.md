# List of useful tricks:

* `asm volatile("" : : "r,m"(my_var) : "memory");` replace my_var with your variable to avoid compiler optimization

* `grep -rnw . -e "text"` search for "text" in all files and folders 