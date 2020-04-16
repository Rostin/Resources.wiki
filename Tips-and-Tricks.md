# List of useful tricks:

* `grep -rnw . -e "text"` search for "text" in all files and folders 
* `grep -rl 'windows' ./ | xargs sed -i 's/windows/linux/g'` search in all files and replace windows with linux


# C++ tips & tricks

* `asm volatile("" : : "r,m"(my_var) : "memory");` replace my_var with your variable to avoid compiler optimization

* base class destructors should be declared either public and virtual, or protected and nonvirtual.

* In accord with [THIS](http://www.gotw.ca/publications/mill18.htm) rule by Herb Sutter, the destructor of `Base` should be either virtual or protected. 

* If you need to assign a value to a variable using an if-else / switch statement, try and use a self invoking lambda instead, as you can make it const e.g;

### Bad
    
***
 `std::string str;` <br />
      `switch(myInt)`  <br />
      `{`      <br />
           `case 0: str = "0"; break;`  <br />
           `case 1: str = "1"; break;`  <br />
           `default: str = "-1"; break;`  <br />
      `}`   <br />
***

### Good

`const std::string str = [&](){ `  <br />
 `switch(myInt)`  <br />
      `{ `     <br />
          ` case 0: return "0";` <br />
           `case 1: return "1";` <br />
           `default: return "-1";` <br />
      `}`  <br />
`}();`   <br />
***





`sudo iptables -I INPUT 1 -i lo -p tcp --dport 8090 -j ACCEPT`           
`sudo /sbin/iptables -A INPUT -p tcp --destination-port 8888 -j DROP`
