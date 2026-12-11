# zsh history and history expansion

## a history of shell history manipulation

`fc` is POSIX; zsh adds `-m` (match a pattern) and allows `old=new` outside `fc -s`.

`history` (common, but not POSIX) is `fc -l` in zsh, and `r` (from ksh) is `fc -s`.

History expansion (`!!`, `!$`, `^old^new`, modifiers) comes from csh, not POSIX `sh`; bash supports nearly the same syntax.

## history
```
history -m 'git*' 1       # find all commands starting with git (since history entry 1)
fc -l -m f\* foo=flub     # history is just `fc -l`, which is shorter (and cooler)
                          # here, we list all commands from the last 16 that start with f,
                          # and rewrite 'foo' as 'flub' (-m only searches the range,
                          # which defaults to the last 16; add a first event, e.g. 1,
                          # to search further back)
r old=new git             # run most recent command starting with git, replacing old with new
                          # r is just `fc -e -` (null editor), or equivalently, `fc -s`
fc -5 -1                  # opens the previous five commands together in $EDITOR
                          # reorder, fix, add loops and after :wq the whole block is executed
                          # NB: in Vim, :cq quits with exit status 1, preventing command execution
```

## history expansion

### commands (event designators)
```
!!       # previous command
!grep    # latest command beginning with "grep"
!?grep?  # latest command containing "grep" (final ? optional if nothing further)
!30      # command 30 in history
!-3      # 3 commands ago
```
### args (word designators)
```
!^      # first argument of previous command
!$      # last argument...
!*      # all arguments...
!:2     # argument 2 (word 0 = command)
!:2-4   # arguments 2 through 4
!:2*    # arguments 2 through the last
```
### fancier than anyone with a mouse to copy-paste probably needs
Word designators can be attached to event designators. So:
```
!grep:$        # last argument of latest command beginning with grep
!?config?:2    # second argument of latest command containing "config"
!-3:*          # all arguments from three commands ago
```
### modifiers
```
!$:h           # directory portion of previous final argument
!$:t           # filename portion
!!:s/old/new/  # replace first occurrence (!!:gs/old/new/ for all occurrences)
^old^new       # shorthand for :s modifier on previous command (so, only first occurrence)
```
