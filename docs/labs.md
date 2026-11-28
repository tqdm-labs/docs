# Work with labs

A lab defines the environment. A session is a running instance of that lab. The commands available to you depend on your organisation and role.

## Browse available labs

```console
$ tqctl lab ls
$ tqctl lab describe <lab-slug>
```

## Start or inspect a session

To launch a published lab, run `tqctl start <lab>` or use the tqdm.sh web interface. Exams are started in the browser. Then inspect your session from the CLI:

```console
$ tqctl session ls
$ tqctl session describe <session-id>
```

Authors with a local manifest can start a session from that file:

```console
$ tqctl session create -f path/to/lab.yaml
```

This command validates and submits a local definition. It does not accept a catalog lab identifier. Your account must have permission to create the session.

## Check your tasks

```console
$ tqctl task ls <session-id>
$ tqctl task check <session-id>
```

To run a single task's check, add `--task <task-id>`. Use the lab's instructions to decide when to run a check.

## Run a command

```console
$ tqctl exec <session-id> -- uname -a
```

For a lab with several machines, select one with `-m`:

```console
$ tqctl exec <session-id> -m <machine-name> -- uname -a
```

## End a session

```console
$ tqctl session destroy <session-id>
```

Ending a session stops its machines. A lesson or playground that saves comes back where you left it at your next start, see [Saved labs](#saved-labs). Anything that is not saved is gone, so copy out what you need first. To take an exam, use the web interface and follow your instructor's instructions.

## Saved labs

A lesson or playground is saved when its session ends. When you start the same lab again in the same place, your own account or the same organisation, it picks up where you left it, with your files, your installed software and your passed tasks.

- **Only the main machine is kept.** That is the machine you work on, the first one the lab lists that is not hidden. Every other machine starts fresh each time.
- **A lab with one machine is saved.** A lab with more machines is saved only when its author turned saving on, and a lab can turn it off. Exams are never saved.
- **A resume restarts the machine from its disk.** Files are kept. Programs that were running are not running, so start them again. The machine may have a new address, and its setup scripts do not run again.
- **Your passed tasks are remembered apart from the copy.** They stay passed after a republished lab changes, as long as the task still exists.

You can keep ten saved labs. A lab you start beyond ten runs but is not saved, and its end screen says so. A lab with every task passed is kept for three days and does not count toward the ten. Any other copy is deleted six months after you last started it, and you are emailed a week before. A lab larger than 2 GiB is not saved. Only the person who started a lab gets its saved copy.

If you start a lab while its last session is still being saved, you are told to try again in a minute. A lab runs once at a time in each place.

```console
$ tqctl saved ls
$ tqctl saved rm <lab-slug>
```

`saved ls` lists your saved labs in every place, with their size and the date each is deleted, and says how many count toward the ten. `saved rm` deletes one copy and keeps your passed tasks. If the lab is saved in two places, add `--place`.

In the web app, the Saved labs page lists the same copies. **Start over** on a lab's card deletes its saved copy and its passed tasks, and the next start is fresh. Leaving an organisation deletes the copies you made in it.

## Author a lab

<span class="org-badge"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M11.562 3.266a.5.5 0 0 1 .876 0L15.39 8.87a1 1 0 0 0 1.516.294L21.183 5.5a.5.5 0 0 1 .798.519l-2.834 10.246a1 1 0 0 1-.956.734H5.81a1 1 0 0 1-.957-.734L2.02 6.02a.5.5 0 0 1 .798-.519l4.276 3.664a1 1 0 0 0 1.516-.294z"/><path d="M5 21h14"/></svg>Organisations</span>

To write your own lab, test it in a session, and push it to your organisation, follow [Author a lab](authoring.md).
