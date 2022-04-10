This page covers the functionality of *Pixelly*'s internal console command line interface.

# Commands

## call

`call <script>.lua [args...]`

`call` runs a "system" script relative to the current working directory. And passes the following arguments on to that script.

### Example

```
> call hello.lua Dave
Hello, Dave!
```

## help

`help` displays a list of the commands supported by the command line

### Example

```
> help
List of commands:
- call <script> [args...]
- cd [dir]
- cls
- dir/ls
- exit
- help
- load <cart>
- new
- run
- save [cart]
- unload
```

## load

`load <cart>.pxly`

`load` loads a *Pixelly* cartridge file for editing/running.

### Example

```
> load hello.pxly
Loaded cartridge 'hello.pxly'
```

## run

`run` runs the currently loaded *Pixelly* cartridge.

### Example

```
> run
ERROR: No cartridge file loaded.
> load hello.pxly
Loaded cartridge 'hello.pxly'
> run
Running cartridge...
```

## dir

`dir` shows contents of current working directory

### Example

```
> dir
hello.pxly system_script.lua some_directory/
```

## ls

`ls` is an alias for [`dir`](#dir)

## cd

`cd [<directory>]`

`cd` Changes the current working directory.

If called without arguments outputs the current working directory.

### Example

```
> cd
C:\Users\username\AppData\Pixelly\storage
> cd some_directory
C:\Users\username\AppData\Pixelly\storage\some_directory
```

## cls

`cls` Clears the command line screen

## exit

`exit` Exits *Pixelly*

## save

`save [cartridge]`

`save` with arguments, saves the currently loaded cartridge to the indicated file.

`save` without arguments, save the currently loaded cartridge to the file it was loaded from.

## new

`new` loads a new, unsaved, cartridge into memory.

## unload

`unload` unloads the currently loaded cartridge from memory.
