
# Command-Line Help for `tedo`

This document contains the help content for the `tedo` command-line program.

**Command Overview:**

* [`tedo`↴](#tedo)
* [`tedo tasks`↴](#tedo-tasks)
* [`tedo tasks add`↴](#tedo-tasks-add)
* [`tedo tasks edit`↴](#tedo-tasks-edit)
* [`tedo tasks remove`↴](#tedo-tasks-remove)
* [`tedo tasks complete`↴](#tedo-tasks-complete)
* [`tedo tasks list`↴](#tedo-tasks-list)
* [`tedo tasks remove-completed`↴](#tedo-tasks-remove-completed)
* [`tedo tasks clear`↴](#tedo-tasks-clear)
* [`tedo tasks complete-all`↴](#tedo-tasks-complete-all)
* [`tedo tasks decomplete-all`↴](#tedo-tasks-decomplete-all)
* [`tedo tasks change-all`↴](#tedo-tasks-change-all)
* [`tedo tasks search`↴](#tedo-tasks-search)
* [`tedo profiles`↴](#tedo-profiles)
* [`tedo profiles set`↴](#tedo-profiles-set)
* [`tedo profiles remove`↴](#tedo-profiles-remove)
* [`tedo profiles list`↴](#tedo-profiles-list)
* [`tedo undo`↴](#tedo-undo)

## `tedo`

Tedo is a simple terminal TO-DO manager for people who don't like GUIs.

**Usage:** `tedo [OPTIONS] [COMMAND]`

###### **Subcommands:**

* `tasks` — Actions with tasks
* `profiles` — Actions with profiles
* `undo` — Undo the latest change

###### **Options:**

* `-c`, `--config <CONFIG>` — Another path to the config file



## `tedo tasks`

Actions with tasks

**Usage:** `tedo tasks [COMMAND]`

###### **Subcommands:**

* `add` — Add a task
* `edit` — Edit a task
* `remove` — Remove a task
* `complete` — Complete a task
* `list` — List all tasks in current profile
* `remove-completed` — Remove all completed tasks in current profile
* `clear` — Remove all tasks in current profile
* `complete-all` — Complete all tasks
* `decomplete-all` — Decomplete all tasks
* `change-all` — Reverse importance from all tasks
* `search` — Search in profiles



## `tedo tasks add`

Add a task

**Usage:** `tedo tasks add [OPTIONS] <TASK>`

###### **Arguments:**

* `<TASK>` — Task name

###### **Options:**

* `-i`, `--importance <IMPORTANCE>` — Change task importance (requires a task number)
* `-r`, `--recurrence <RECURRENCE>` — Recurrence time, for example: 6m (6 month), 1d (1 day), 4h (4 hours), 100s (100 seconds)
* `-e`, `--expire <EXPIRE>` — Expire time, for example: 6m (6 month), 1d (1 day), 4h (4 hours), 100s (100 seconds)



## `tedo tasks edit`

Edit a task

**Usage:** `tedo tasks edit [OPTIONS] --target <TARGET> [EDIT]`

###### **Arguments:**

* `<EDIT>` — Text to change

###### **Options:**

* `-t`, `--target <TARGET>` — Target task (requres a task number)
* `-i`, `--importance <IMPORTANCE>` — Change task importance (requires a task number)
* `-r`, `--recurrence <RECURRENCE>` — Recurrence time, for example: 6m (6 month), 1d (1 day), 4h (4 hours), 100s (100 seconds)
* `-e`, `--expire <EXPIRE>` — Expire time, for example: 6m (6 month), 1d (1 day), 4h (4 hours), 100s (100 seconds)



## `tedo tasks remove`

Remove a task

**Usage:** `tedo tasks remove <TASK>`

###### **Arguments:**

* `<TASK>` — Task number



## `tedo tasks complete`

Complete a task

**Usage:** `tedo tasks complete <TASK>`

###### **Arguments:**

* `<TASK>` — Task number



## `tedo tasks list`

List all tasks in current profile

**Usage:** `tedo tasks list [OPTIONS]`

###### **Options:**

* `-s`, `--sort <SORT>` — Sort tasks by importance/date/time
* `-r`, `--reverse` — Reverse sort direction

  Default value: `false`



## `tedo tasks remove-completed`

Remove all completed tasks in current profile

**Usage:** `tedo tasks remove-completed`



## `tedo tasks clear`

Remove all tasks in current profile

**Usage:** `tedo tasks clear`



## `tedo tasks complete-all`

Complete all tasks

**Usage:** `tedo tasks complete-all`



## `tedo tasks decomplete-all`

Decomplete all tasks

**Usage:** `tedo tasks decomplete-all`



## `tedo tasks change-all`

Reverse importance from all tasks

**Usage:** `tedo tasks change-all`



## `tedo tasks search`

Search in profiles

**Usage:** `tedo tasks search [OPTIONS] <TEXT>`

###### **Arguments:**

* `<TEXT>`

###### **Options:**

* `-p`, `--profile <PROFILE>` — Profiles for search. It can be used multiple times, for example: tedo tasks search --profile Tasks --profile Ideas TEXT
* `-i`, `--ignore-case <IGNORE_CASE>` — Ignore case by searching. Default can be set in the config file

  Possible values: `true`, `false`




## `tedo profiles`

Actions with profiles

**Usage:** `tedo profiles [COMMAND]`

###### **Subcommands:**

* `set` — Set or create a profile
* `remove` — Remove a profile
* `list` — List all profiles



## `tedo profiles set`

Set or create a profile

**Usage:** `tedo profiles set <PROFILE>`

###### **Arguments:**

* `<PROFILE>` — Profile name



## `tedo profiles remove`

Remove a profile

**Usage:** `tedo profiles remove <PROFILE>`

###### **Arguments:**

* `<PROFILE>` — Profile name



## `tedo profiles list`

List all profiles

**Usage:** `tedo profiles list`



## `tedo undo`

Undo the latest change

**Usage:** `tedo undo`
