# vumanad

vumanad is a small command-line program. It is for the moment when somebody hands you an unfamiliar thing and asks what is in it. You run one command, you read a short summary, and you know where to look next. It asks for no setup before the first use, and it runs happily over a remote shell where nothing graphical is available to you.

Work through the sections below in order if this is your first time. You will put the program in place, point it at something harmless, learn which switches matter for bigger jobs, and find out how to tell success from failure in a script. Returning readers can jump to the settings table, which lists every switch with its starting value. Practise on a copy first; that habit costs a few seconds and removes any worry about disturbing something that other people are relying on right now.

## What you get

vumanad is a SQLite database inspector written in Python. Hand it a file and it lists the tables, the columns with their declared types, the indexes and the number of rows in each table. That answers the usual opening questions before you write a single query. You can save preferred options in a config file.

## Install

Copy the single file `vumanad` into a directory on your path and set the executable bit. To build from source instead, build it and copy the resulting binary to the same place.

## Task: get an overview

```bash
vumanad library.db
```

## Task: dig into one table

```bash
vumanad library.db --table loans --batch-size 128 --timeout 120
```

Row counts on a very large table take the longest, so narrowing to one table is the quickest way to an answer.

## Options

Store your habits in `vumanad.json`; a flag typed at the prompt overrides the stored value.

| Flag | Purpose | Starts as |
|---|---|---|
| `--table NAME` | report on one table only | all tables |
| `--batch-size N` | rows read per step, up to 128 items | 128 |
| `--timeout S` | stop after S seconds | 120 |
| `--port P` | local port for the program | 13583 |
| `--config PATH` | use another settings file | `vumanad.json` |

## Exit codes for scripts

- `0` ok, the inspection completed.
- `1` problems found, such as an index that refers to nothing or a damaged page.
- `7` bad input: a missing path, or a file that is not what it claims to be.

## Sample output

```
library.db
  books      4 columns   2 indexes    1,812 rows
    id INTEGER pk, title TEXT, isbn TEXT, added TEXT
  members    3 columns   1 index        240 rows
  loans      5 columns   0 indexes    9,377 rows
note: loans has no index on member_id
```

The closing note is worth acting on. A table that is searched by member but has no index will feel slow long before it looks large.

## Limitations

vumanad describes structure and size. It does not edit rows, repair damage or migrate a schema, and it will not explain why a particular query is slow. Its hint about a missing index comes from column names and declared keys, so confirm it against the queries your application really sends.

A file that another process is writing can give counts that are already old when you read them. Take a copy when you need a stable picture. Encrypted files cannot be opened and will be reported as bad input. Views and triggers are named, but their logic is not analysed.

When you pass a finding to a colleague, paste the summary together with the command you typed. They can then repeat it on their own copy and see whether the numbers agree.

Keep it simple at first. Run it, scan the list, and pick the table that looks odd. Ask why it is so big or so small. Then look at that one on its own. You will learn more in a few short runs than in an hour of blind guesses. Note what you saw, so the next one on the team does not start from zero.

Organisations inheriting undocumented applications frequently establish preliminary inventories before authorising modifications, substantially diminishing misunderstandings regarding responsibility, retention obligations and anticipated migration complexity.
