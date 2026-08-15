This little guide will help you install Wi and print your very first "Hello, World!"

# Installation

## Windows
1. Download the interpreter from the [latest release](https://github.com/cyxigo/wi/releases/latest)
2. Put it anywhere you want and add it to `PATH`
3. Open `cmd.exe` (or your favorite terminal) and type:
```bash
wi --version
```
4. If you see `Wi 7.4.0-beta Copyright (C) 2026 cyxigo`, installation is complete!

## Linux
1. Download the interpreter from the [latest release](https://github.com/cyxigo/wi/releases/latest)
2. Put it in `/usr/bin`
3. Open your favorite terminal and type:
```bash
wi --version
```
4. If you see `Wi 7.4.0-beta Copyright (C) 2026 cyxigo`, installation is complete!

# Hello World
Create a new file and name it `hello.wi`, then, in file, type simply:
```js
print("Hello, World!");
```
Run it with:
```bash
wi hello.wi
```
You should see:
```
Hello, World!
```
Congratulations! Wi is installed and working. So what are you waiting for? Start with learning about its [syntax](https://github.com/cyxigo/wi/wiki/Syntax)!