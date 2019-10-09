## Use keys to remotely SSH without password.         
Generate keys          

ssh-keygen          
follow the promp (save the key somewhere easy to access)         

add public key to ${HOME}/.ssh/authorized_keys         

## VSCode stuff         

Install C/C++ for Visual Studio Code          
Install Visual Studio Code Remote Development Extension Pack         
Install Visual Studio Code Remote - SSH         
Install Visual Studio Code Remote - SSH: Editing Configuration Files         
Install Visual Studio Code Remote - SSH: Explorer         

CTRL+SHIFT+P -> Connect to SSH Host -> Add New SSH Host         

Edit configuration file example         

Host test         
  User someUserName         
  HostName xxx.xxx.xxx.xxx         
  IdentityFile C:\DevTools\id_rsa       ->Path to generated key            
  IdentitiesOnly true         


CTRL+SHIFT+P -> Connect to SSH Host -> Choose your target host         

Install C/C++ for Visual Studio Code on remote target for ease of use         

CTRL+SHIFT+B -> Create new task json         


`{`         
    `// See https://go.microsoft.com/fwlink/?LinkId=733558 `         
    `// for the documentation about the tasks.json format`         
    `"version": "2.0.0",`         
    `"tasks": [`         
        `{`         
            `"type": "shell",`         
            `"label": "g++ build active file",`         
            `"command": "${HOME}/git/myApp/buildall.sh",`         
            `"problemMatcher": [`         
                `"$gcc"`         
            `],`         
            `"group": "build"`         
        `}    `         
    `]`         
`}`         



F5 -> createa new launch.json         


`{`         
    `// Use IntelliSense to learn about possible attributes.`         
    `// Hover to view descriptions of existing attributes.`         
    `// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387`         
    `"version": "0.2.0",`         
    
    `"configurations": [`         
        `{`         
            `"preLaunchTask": "echotest",`         
            `"name": "(gdb) Launch",`         
            `"type": "cppdbg",`         
            `"request": "launch",`         
            `"program": "${HOME}/myApp/name.out",`         
            `"args": [],`         
            `"stopAtEntry": false,`         
            `"cwd": "${HOME}/myApp/",`         
            `"environment": [],`         
            `"externalConsole": false,`         
            `"MIMode": "gdb",`         
            `"miDebuggerPath": "gdb",`         
            `"setupCommands": [`         
                `{`         
                    `"description": "Enable pretty-printing for gdb",`         
                    `"text": "-enable-pretty-printing",`         
                    `"ignoreFailures": true`         
                `}`         
            `]`         
        `}`         
    `]`         
`}`         


cat /proc/sys/fs/inotify/max_user_watches         

The limit can be increased to its maximum by editing /etc/sysctl.conf and adding this line to the end of the file:         

fs.inotify.max_user_watches=524288         


The new value can then be loaded in by running sudo sysctl -p.          


To build press Ctrl+shift+b         

To run gdb press F5         

To change target ESP comment and uncomment in tasks.json         













