This little guide will help you install Wi and print your very first "Hello, World!"

# Installation

Windows or Linux, it doesn't matter – steps to install Wi are **identical** on both:

1. Download the archive from the [latest release](https://github.com/cyxigo/wi/releases/latest)
2. Extract it anywhere you want and add the `bin` directory to `PATH`
3. Verify install by typing the following command:

```bash
wi --version
```

4. Confirm that the command prints the installed version of Wi!

> [!NOTE]
> Keep the `bin` directory next to `lib`: `import` looks for scripts and libraries in `lib/wi` next to `bin`.

# Hello World

Create a new file and name it `hello.wi`, then, in file, type simply:

```
std::puts("Hello, World!");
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

# Command line

Running `wi` without a script starts the REPL. Unfinished input (an open `{`, a missing `;`) continues on the next line with a `...` prompt, and everything you define sticks around for the following lines. Usage is `wi [options] [script] [args]`, available options:

| Option                 | Description                                |
| ---------------------- | ------------------------------------------ |
| `-h`, `--help`         | Show help                                  |
| `-v`, `--version`      | Show version information                   |
| `-pc`, `--print-code`  | Print bytecode after compilation           |
| `-sgc`, `--stress-gc`  | Run garbage collection on every allocation |
| `-lgc`, `--log-gc`     | Log garbage collection                     |
| `-nw`, `--no-warnings` | Suppress compiler warnings                 |

Options go **before** the script path.

## Script arguments

Everything after the script path goes to your script as is, and `os::args` gives it back to you (first item is the script path):

```
%% args.wi
std::puts(os::args()->join(", "));
```

```bash
wi args.wi hello -world
```

```
args.wi, hello, -world
```

Arguments after the script path are never treated as options, even if they start with `-`.
