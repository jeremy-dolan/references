# Git notes

## Commit Selectors
> Single commit selection syntax and symbolic refs.

```sh
git rev-parse HEAD                # Resolve HEAD to the current commit ID.
git rev-parse @                   # @ is shorthand for HEAD.
git rev-parse HEAD^               # Resolve the first parent.
git rev-parse HEAD^2              # Select second parent of a merge commit.
git rev-parse HEAD~5              # Walk first-parent ancestry five times.
git rev-parse main                # Resolve branch ref to its commit ID.
git rev-parse v1.2.0^{}           # Dereference annotated tag to underlying object.
git rev-parse HEAD@{yesterday}    # Resolve HEAD reflog entry by date expression.
git rev-parse @{-1}               # Resolve the previous branch or commit you had checked out.
git rev-parse @{u}                # Resolve current branch's upstream ref (pull source)
git rev-parse @{push}             # Resolve current branch's push destination ref
```
On parent enumeration (^n): When merging a feature into `main` creates a merge
commit, its *first* parent is the old tip of `main` and its *second* parent is
the feature tip. `~` follows the same chain as `git log --first-parent main`,
skipping the commits brought in through second parents. A fast-forward creates
no merge commit, so feature commits on that chain count individually.

On pull source and push destination refs (@{u} and @{push}): these are
(typically) the local, remote-tracking references, and can be stale. For
live values: `git ls-remote --symref origin`

For named references, you can use `--symbolic-full-name` to obtain the fully
qualified ref name instead of the object ID:

```
git rev-parse --symbolic-full-name main   # "refs/heads/main"
git rev-parse --symbolic-full-name @{u}   # "refs/remotes/origin/main"
```

## Revision Ranges
> Compare sets of commits using dots, exclusions, and ancestry operators.

```sh
git log main..feature             # Show commits in feature not in main.
git log main..                    # Omitted endpoint defaults to HEAD (main..HEAD).
git log main...feature            # Show commits unique to either side.
git log --left-right main...HEAD  # Mark commits unique to main with `<` and HEAD with `>`.
git diff main..feature            # Compare the tip of main to the tip of feature.
git diff main...feature           # Compare the merge base of main and feature to the tip of feature.
git log HEAD ^origin/main         # Commits reachable from HEAD but not origin/main.
git log --ancestry-path A..B      # Show only commits on ancestry chain between two points.
git log --first-parent main       # Follow merge history on the mainline.
git log --oneline 'HEAD^-'        # If HEAD is a merge, show it and the commits it brought in.
```

With `git diff A...B`, the right-hand ref supplies the tip. Swap the arguments to compare the merge base to the other tip.

## Path and Object Selection
> Address blobs, trees, and paths inside specific revisions.

```sh
git show HEAD:README.md                  # Print file content from a revision.
git show feature:src/app.ts              # Read file content from another branch.
git ls-tree HEAD [-r] [src/]             # List files [recursively] for objects in CWD or in optional [path].
git cat-file -t HEAD^{tree}              # Inspect object type after rev resolution.
git cat-file -p HEAD^{tree}              # Display the entries in HEAD’s root tree.
git rev-parse --verify feature^{commit}  # Require object to resolve to a commit.
```

## Special Selectors and Search
> Commit selectors using message, path, and regex helpers.

```sh
git rev-parse ":/fix login"             # Find youngest reachable commit with matching message text.
git rev-parse "HEAD^{/fix login}"       # Find youngest matching commit reachable from HEAD.
git log --all --grep="security fix"     # Find commits across all refs matching message text.
git log --follow -- path/to/file        # Continue file history across renames.
git log --topo-order --graph --oneline  # Display commit graph respecting topology.
git rev-list --parents -n 5 HEAD        # Include parent IDs in output.
```

### :/ ambiguity (both commit-message search and repository root)
`:/` has two meanings depending on whether Git expects a revision or a path.
* Revision: `git rev-parse ':/fix login'` finds the youngest commit reachable
  from any ref (HEAD or anything under refs/) whose message matches the regex
  "fix login".
* Path: `git restore -SW :/` uses `:/` as a pathspec anchored at the repository
  root. With nothing after the slash, it selects the whole tree.

Commands like `git log` that can match both a revision and a path can reject an
ambiguous use: In a repo with a root file called needle *and* a commit message
containing needle, `git log ':/needle'` errors with `fatal: ambiguous argument
':/needle': both revision and filename`. Moving `--` from one side to the other
changes which meaning Git uses:

```sh
git log ':/needle' --  # Start at the most recent reachable commit whose message matches needle.
git log -- ':/needle'  # Show history for the root-level file needle.
```


# Other notes

## Reflog

A reflog is Git’s local record of where `HEAD` or a branch has pointed over
time. `HEAD`'s reflog records activity across branches, including switches,
commits, and resets. A branch's reflog records updates to that branch's tip.
Unreachable entries in the reflog are eligable for expiration after 30 days by
default (though there are no guarantees, e.g., deleting a branch immediately
deletes that branch's reflog). The `refs/stash` reflog is a special case and
never expires by default.

For a given ref, `<ref>@{0}` is its latest recorded value and `<ref>@{1}` is
its previous value. Reflogs are per-ref (HEAD, local branches, remote-tracking
branches, refs/stash...), so if `main` moved from commit A to commit B,
`main@{1}` names A even after you make commits on another branch.

```sh
git reflog             # List recent updates to HEAD.
git reflog [show] main # List recent updates to main.
git reflog --all       # List recent updates across all references.
git show 'HEAD@{1}'    # Show the commit HEAD pointed to before its last update.
git show 'main@{1}'    # Show the commit main pointed to before its last update.
```

## Compare changes and stashes

```sh
git diff HEAD         # Compare HEAD to the worktree (net effect of staged and unstaged changes)
git diff stash@{0}    # Compare the latest stash snapshot to the current worktree
git stash show -p     # Show what the latest stash changed relative to the commit it was based on (stash@{0} is the default)
git stash -u          # Include untracked (but not ignoreed) files in the stash (and delete from worktree)
```

## reset: move the current branch, and optionally the index and working tree with it

> Practical summary: In the normal case (when HEAD is attached), this moves the
> current branch to a given commit (--soft), optionally making the index
> (--mixed, *the default*) and the worktree (--hard) match.

```sh
git reset --soft HEAD~1    # Move the tip of the current branch back one.
                           # Keep the index and working tree as they are.
git reset HEAD~1           # Default --mixed. Move tip, make index match new HEAD, keep worktree.
                           # effectively: "undo" the commit and "clear" the index
git reset --hard HEAD~1    # Move the tip and reset the index and tracked working files.
                           #   Warning: hard reset can silently overwrite or delete untracked
                           #   files and directories that obstruct writing tracked files from
                           #   the target. (Unobstructed untracked files are left alone.)
                           #   Files hidden by gitignore are not protected from clobbering.
git reset --hard           # HEAD is the default target, so nothing moves, and then
                           #   staged and unstaged but tracked changes are discarded.
```

`reset` can change a branch's history. Commits removed from the branch may
still be reachable from another ref. To recover a previous tip, find its hash
with `git reflog` and give it a branch with `git branch <name> <hash>`.

`reset` works by updating `HEAD`, but `reset` never changes whether `HEAD` is attached.
* When `HEAD` is attached, it is a symbolic ref (`.git/HEAD` contains something
  like "`ref: refs/heads/main`".) Ref updates dereference symbolic refs by
  default, so the write passes through HEAD and lands in `refs/heads/main`.
  HEAD stays attached.
* When `HEAD` is detached, it is an ordinary ref (`.git/HEAD` contains a commit
  SHA), and there's nothing to pass through to, so the write replaces HEAD
  itself. HEAD stays detached.
(Incidentally, `commit` updates `HEAD` in this same way).

`git reset` also has a path form that restores files to the index and does not
update HEAD, but git restore has superseded these uses. See below.

## restore: copy some file's version to the worktree (or, optionally, index)

`git restore` copies a path's contents from a source (the index or a commit)
into the working tree, the index or both, and never moves `HEAD` or a branch.

```sh
git restore foo.py                                    # copy foo.py from stage to worktree
git restore --source=a1b2c3d foo.py                   # copy foo.py from SHA to worktree
git restore --staged foo.py                           # Restore index from HEAD (worktree untouched)
                                                      # effectively: "unstage" a file or path
git restore --staged --worktree --source=main foo.py  # Restore both copies from main.
git restore -SW foo.py                                # Restore both copies from HEAD. (short form)
git restore -SW :/                                    # Restore index and all tracked work files from HEAD
```

## switch: change which branch you're on

```sh
git switch -                  # switch back to the previous branch
git switch -c feature main    # create feature at the tip of main and switch to it.
git switch --detach HEAD~2    # inspect an older commit with HEAD detached.
git switch -c fork HEAD~2     # create a branch at that commit, so new commits stays reachable
```

## Branch/path ambiguity in `checkout` and `reset`, and their successors

`git checkout` has two modes depending on whether it is given a branch (or
other commit) or a path, so `git checkout foo` could mean different things
depending on whether `foo` was a branch or a path.

1) checkout's *branch* mode changes `HEAD`: it points `HEAD` at a given branch
   (or detaches it at a given commit), and updates the index and working tree to
   match (carrying uncommitted changes along)
2) checkout's *path* mode doesn't change any refs: it overwrites the named
   paths in the index and worktree with their contents from a given commit
   (or, if no commit is given, in the worktree from the index).

Git 2.23 (2019) introduced `git switch` and `git restore` to disambiguate and
["supersede"](https://git-scm.com/docs/BreakingChanges#_superseded_features_that_will_not_be_deprecated)
`git checkout`. `git switch` was introduced to change branches, and `git
restore` to change files.

`git reset` also has a similar branch/path usage split:
1) reset's *branch* mode changes where the current branch points (or where a
   detached `HEAD` points--see `reset`, above): it writes the specified commit
   to `HEAD` and makes the index (by default) and worktree (optionally, with
   --hard) match.
2) reset's *path* mode doesn't change any refs: it overwrites the named paths
   in the index (*only*) with their contents from a given commit (default `HEAD`).

`reset`'s path mode is now covered by `git restore --staged`.

Summary of the old-style ambiguous path modes:

| Old command                       | Copies from             | Writes to          | New Style
|---|---|---|---|
| `git reset [<commit>] -- <path>`  | commit (default `HEAD`) | index              | git restore -S [--source=<commit>] <path>
| `git checkout -- <path>`          | index                   | worktree           | git restore --overlay¹ <path>
| `git checkout <commit> -- <path>` | commit                  | index and worktree | git restore --overlay¹ -SW [--source=<commit>] <path>

¹: Path-mode `checkout` defaults to `--overlay`, which preserves tracked paths
absent from the source commit. `git restore` removes those paths by default.
Add `--overlay` to `git restore` to preserve them (e.g., if you restore an
older version of a directory with `--overlay`, files you’ve added and committed
since then are carried forward if they didn’t exist in the older version.

### Case studies

Minus some bookkeeping (e.g., reflog entries), assuming we're in a normal
state (e.g., no merge in progress), and there aren't edge-case collisions,
these pairs do the same thing:

Restore the index from HEAD, i.e., unstage everything:
* `git reset`
* `git restore --staged :/`

Restore the index and worktree from head:
* `git reset --hard`
* `git restore --staged --worktree :/      # or, -SW`

Both of these commands restore the index and worktree from `<SHA>` and update
`HEAD` (although uncommitted changes are handled differently):
* `git reset --hard <SHA>`
* `git checkout <SHA>`

The difference is that (assuming `HEAD` is attached to a branch) `reset`
changes that branch by moving its tip. This is because when `reset` updates
`HEAD`, it follows symbolic references (`git update-ref HEAD <SHA>`), so the
write to HEAD passes through to the branch it references. But when `checkout
<SHA>` updates `HEAD`, it doesn't follow symbolic references (`git update-ref
--no-deref HEAD <SHA>`), so the `<SHA>` is written directly to `HEAD` and
`HEAD` ends up detached. (When a branch name is provided to `checkout` instead
of a `<SHA>`, `checkout` will write the symbolic ref to `HEAD`).
