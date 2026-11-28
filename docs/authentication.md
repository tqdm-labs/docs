# Sign in

`tqctl` signs you in through your browser. Each installation has its own CLI session, which you can revoke without signing out your other devices.

```console
$ tqctl auth login
```

Check the approval code, account, and organisation before you approve. The approval expires after ten minutes.

## Sign in without opening a browser

```console
$ tqctl auth login --no-browser
```

Open the printed URL in a browser where you can sign in. Approve only a request you started, and match its code to your terminal.

## Check your account

```console
$ tqctl auth whoami
```

Your CLI stays bound to the organisation, or to your own account, that you approved it for. Switching in the browser does not switch the CLI. Run `tqctl auth login` again to choose a different one.

## Your account and lab time

You can have your own account, a seat in an organisation, or both. Each lab you start counts where you started it.

- **Your own account** has hours of lab time. A new account starts with one hour, and only tqdm.sh adds more. A lab that starts with less time left than its length runs shorter, and with none left it does not start. Your account runs one lab at a time, for up to 30 minutes, unless tqdm.sh has set other limits for you.
- **An organisation** gives each person with a seat a daily allowance of lab time, 8 hours in any 24 by default. The allowance frees up by itself as time passes. A lab started near the limit ends at it. With the allowance used up a start is refused, and the message says when time frees up. Each organisation has its own allowance, and exams never count against it.

A seat is taken when you join an organisation, not when you are invited. If the organisation has no free seat, ask its owner. When an organisation's plan has ended, its labs do not start.

## Sign out

```console
$ tqctl auth logout
```

This revokes the CLI session and removes its stored sign-in. It does not end your running lab sessions.

## Credentials and configuration

The default API endpoint is `https://tqdm.sh`. Configuration is stored in `~/.config/tqctl/config.yaml`, or under `$XDG_CONFIG_HOME/tqctl` when that variable is set. Treat the file as a credential: do not share it or commit it.

`TQDM_API` overrides the configured endpoint. `TQDM_TOKEN` overrides the stored credential. If the CLI appears to use an unexpected account or endpoint, run `tqctl auth whoami` and check those environment variables.

## Use tqctl in automation

Use an API key supplied by your organisation rather than copying your personal CLI credential into a pipeline. Store it in your CI secret manager and expose it as `TQDM_TOKEN`. A key acts as its issuing account and uses that account's lab time. Key permissions depend on that account and organisation.

Avoid putting tokens directly in commands, logs, screenshots, or shared shell history.
