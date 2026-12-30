---
name: gitto
description: Make a second, independent checkout of a repository that already has its submodules, node_modules, build output and local configuration in place, for free. Use when work needs its own checkout, when several tasks or agents run on one repository at once, when reaching for `git worktree`, when a checkout is needed only until the work merges, or when asked where a clone came from or whether one is safe to delete. Also use when someone says the project takes too much disk, wants old copies cleaned up, or wants one kept.
---

# gitto

`git clone` copies history. `git worktree` shares history and gives a second
checkout of the tracked files. Both leave behind everything git does not track,
so each new checkout installs and builds again what the last one already has.

`gitto` copies the whole working directory through the filesystem, which costs
nothing until either side writes, and then repoints what the move broke.

    cd <the canonical checkout>
    gitto new auth-fix
    cd ../<canonical>-auth-fix

Measured on a 13 GB checkout with four submodules: 21 seconds, 60 MB of real
disk, `node_modules` and a 2.4 GB prebuilt dependency already in place.

## Speaking with the person

The person may never open a terminal. Run the commands yourself and say what
happened in their language and in plain words: a clone is "a copy of the
project", the canonical is "the original", and a cleanup "freed 12 GB and removed
two finished copies". Give no command to type. Ask only when work could be lost,
and then say what the work is.

| they say | run |
| --- | --- |
| "do these two things at once" | `gitto new` for each |
| "why is this so big", "clean up", "I am out of disk" | `gitto cleanup` |
| "keep this copy" | `gitto keep <name>` |
| "throw that one away" | `gitto remove <name>`, and read a refusal back as a question |

## When to reach for it

Reach for it when work wants its own checkout: parallel tasks, a risky refactor,
a build that must not disturb the one running, a branch kept until it merges.

Reach for it instead of `git worktree` on a filesystem that shares blocks.
A worktree's advantage is a shared object store, which is free here anyway, so
only its costs remain: submodules arrive uninitialised, ignored files are gone,
and the branch namespace and stash stack stay shared with every other worktree.

Do not reach for it to read a different revision. `git show`, `git diff` and
`git cat-file` answer that without a second directory.

## Commands

    gitto new <name> [<base>]   make a clone of the canonical checkout
    gitto list [--measure]      show every clone, how idle it is, what it cost
    gitto remove <name>         remove a clone holding nothing unpushed
    gitto cleanup [--preview]   drop finished clones, share what the rest hold twice
    gitto keep <name> [--off]   leave a clone out of every cleanup
    gitto reuse --when <file> <text> <path>...
                                take built files from a clone that already has them
    gitto prune [--stale <days>] [--remove]
                                drop the lanes nobody came back to
    gitto doctor [<name>]       report what points outside a clone, and what it hosts

`<base>` defaults to `origin/HEAD`, and submodules move to the pointers it
records. Pass `HEAD` to branch where the canonical stands, carrying its
uncommitted work and leaving its submodules exactly as they are.

Run any of these from the canonical checkout or from a clone of it. Each clone
records where it came from in a `.gitto` file, so the commands find the
canonical either way.

## The canonical

One checkout is the canonical, and nothing is worked on there. Clones appear
beside it as `<canonical>-<name>`.

Keep the canonical clean. Untracked files there are inherited by every clone,
which then reports them as uncommitted forever, and `gitto remove` refuses a
clone with uncommitted changes. A dirty canonical therefore disables that
safety check.

`gitto new` prints what it carried from the canonical. When that line names
commits or files you did not expect, the canonical is where to fix it.

## Removing one that still holds work

`remove` and `prune` read the submodules as well as the checkout. A commit made
inside a submodule and pushed nowhere leaves `git status` clean at the top level
once its pointer is committed, and it is the only copy of that work, so it stops
the removal.

`remove <name> --archive` takes such a clone anyway. It bundles the commits the
origin lacks, in the checkout and every submodule, into
`/tmp/gitto-archive/<canonical path>/<name>-<timestamp>`, where the system clears
them after a while (`GITTO_ARCHIVE` moves it). It commits what
was never committed onto `refs/gitto-archive/uncommitted` so the bundle carries
it, and reads every bundle back with `git bundle verify` before deleting
anything. A bundle that does not verify leaves the clone where it was. The
archive holds what git tracks, so ignored build output is not in it.

`prune --stale <days>` is the same for lanes nobody came back to, and with
`--remove` it archives the ones that still hold work.

Removing a clone first moves into the canonical every ignored path the clone
holds and the canonical lacks, so build output made in a lane outlives it. A path
the canonical already has is left alone, and so is one that names the clone.

## Cleaning up

Cleanup runs by itself, at most once a day and in the background, when a session
starts in the project and when `gitto new` makes a clone. When it did something
worth saying, the next session's context carries a note. Pass that on in a
sentence.

It removes a clone only when nobody touched it for seven days, its work is merged,
nothing in it is uncommitted or unpushed, no process runs in it, nobody kept it,
and no settings file git ignores, such as `.env`, differs from the canonical's.
Clones that are old and fail one of those are named and left alone. Offer to
commit and push what such a clone holds. Remove one only when the person says so.

It also finds files of 256 KB and up that hold the same bytes in two clones and
makes them share blocks again. Nothing changes for whoever reads them. A file
changed within the last day, or one a process has open, waits for another day.

A clone somebody returns to for weeks should be kept: `gitto keep <name>`.
`git config gitto.cleanup false` in the canonical turns the automatic runs off.

A script that builds something slow can ask the other clones first. `reuse`
exits non-zero when none of them has it:

    gitto reuse --when vendor/engine/REVISION "$wanted" vendor/engine/bin || build

## Several at once

A clone reads the canonical while it copies and `sync` writes to it, so both take
a lock the canonical carries. Any number of clones can be taken at once; a clone
taken during a `sync` waits for it. A lock whose holder is no longer running is
taken, with a line saying so, and `GITTO_LOCK_TIMEOUT` is how long a run waits
before it gives up.

## What it refuses, and why

**A canonical that is itself a worktree.** Its history lives in another
repository, so a copy of it is not independent. Make the canonical a real clone
once, and take every later checkout from it.

**A filesystem that cannot share blocks.** macOS needs APFS; Linux needs btrfs,
XFS created with `reflink=1`, OpenZFS 2.2+ or bcachefs. ext4 and tmpfs cannot,
and ext4 is the installer default on Ubuntu and Debian. The refusal is
deliberate: a clone there would cost a full copy.

**A clone other worktrees live off.** A clone's submodules can host worktrees
that sit outside it, and removing the clone would delete their git directories
and leave each one a tree of files with a `.git` pointing at nothing. The
refusal names them.

**A clone something is running in.** A process whose working directory is the
clone, or anywhere below it, stops `remove`, `remove --archive` and `prune`, and
is named with its process id. It is often another agent's session. Leave it
running and leave the clone alone unless the user says otherwise.

**A base that collides with the canonical's uncommitted work.** Commit or drop
it there, or take the clone at `HEAD`, which carries it along.

## A worktree that already exists

`gitto adopt <canonical>`, run from inside a git worktree, gives that directory a
repository of its own without moving it. Reach for it before copying files out of
a worktree: untracked work inside a submodule never appears in `git ls-files
--others` at the top level, so a copy leaves it behind without saying so.

## What doctor can see

`doctor` reports references that point outside a clone: git configuration,
symlinks, virtualenv activation scripts, submodule git directories that escaped,
and worktrees the clone hosts.

Given no name it reports the canonical as well. A canonical hosts worktrees like
any other checkout, and it is the one nobody checks before renaming it. For each
hosted worktree, at the top level and at every submodule depth, it holds the
registration against that worktree's own `gitdir` marker and says when the two
disagree. A marker carries an absolute path, so renaming a checkout frees that
address for whatever moves in next, and the marker goes on resolving to a
repository that never registered it.

Never read such a worktree's state from output alone. `git status` inside one
fails with `not a git repository`. The exit status says so; a count of output
lines reports a clean tree. Run `doctor` before renaming, retiring or deleting
any checkout.

It reports what git can see. Nothing in git records that a shell has its cwd
inside a directory, that `~/.ssh/config` runs a script from one, or that a
launch agent watches one. A clean `doctor` means the references git knows about
are in order, and never that a directory is safe to delete. Say it that way.

## Repairing a clone whose git directory was lost

When a directory is left with a `.git` pointing at nothing, the files are
usually intact and only the link is gone. Do not delete it and do not guess
which branch it held.

1. Copy a live git directory for that repository into it (`cp -c -R` on APFS
   costs nothing), then strip `core.worktree` and `core.bare` from the copied
   `config` before running git, or git cannot open the repository at all.
2. Read each candidate into the index without touching the working tree:
   `git read-tree <ref>`, then `git update-index --refresh`, then
   `git diff --shortstat` and `git ls-files --others --exclude-standard`.
   The ref that reports no differences and no untracked files is the one it
   held. Comparing with a stale index instead reports files as deleted that are
   sitting on disk.
3. Point the branch and HEAD at that ref with `update-ref` and `symbolic-ref`
   `checkout` refuses while the index disagrees.
