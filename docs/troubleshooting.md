# Troubleshooting

## `tqctl: command not found`

Check that the installation directory is on your PATH. On macOS, Linux, and WSL:

```console
$ export PATH="$HOME/.local/bin:$PATH"
$ tqctl --version
```

On native Windows, use the PowerShell PATH command in [installation](installation.md#__tabbed_1_2). Open a new terminal after changing your user Path.

## The checksum does not match

Do not run the downloaded file. Delete it and download the binary and checksum manifest again from the same release. If the problem persists, stop and report the release version and filename. The installer does not replace your current binary when verification fails.

## The installer cannot download a release

Check your network connection and whether your organisation permits access to `docs.tqdm.sh`. Do not disable TLS certificate verification. If a proxy or private certificate authority is required, use your organisation's approved configuration.

## The operating system blocks the binary

Follow your organisation's software approval process. A SHA-256 match checks the download against the manifest; it does not mean the binary has Apple notarization or a Windows code signature. Do not disable system protections to install it.

## Sign-in uses the wrong organisation

Run `tqctl auth whoami`. Check whether `TQDM_TOKEN` or `TQDM_API` is set. Select the intended organisation in the browser, then run `tqctl auth login` again.

## Browser approval expired

Start `tqctl auth login` again. Approvals expire after ten minutes. Match the new code shown in your terminal before approving.

## SSH or port forwarding fails

Check that your session is still running and you selected the right machine. The service must be listening on the requested port. See [connection instructions](connections.md). For an exam, return to the browser.

## A forwarded link does not open

"Nothing is answering" means the app is not running yet, or it listens only on `127.0.0.1`. Start it listening on `0.0.0.0` and reload the page. "This link is private" means the link was opened in a browser that has not signed in as someone allowed to open it: select Sign in, or open the link from the Ports panel instead.

## A lab does not start

"The daily lab allowance is used until <time>" means your organisation's daily lab time is spent. Start again after the time shown. "Lab time exhausted" means your own account has no hours left. "Has no free seat" means the organisation is full: ask its owner. "Its plan ended" means the organisation's plan is over. Exams are not counted against the daily allowance.

"Your lab is still being saved. Try again in a minute." means your last session of this lab is still being written. Wait and start it again.

## A lab started fresh

Only a lesson or playground is saved, only its main machine, and only in the place you started it. A lab with several machines is saved only when its author turned saving on. A copy you deleted, one not started for six months, or one that was too large is not kept, and neither is anything beyond your ten saved labs. Run `tqctl saved ls` to see what is kept.

## Report a problem

Include your operating system, CPU architecture, `tqctl --version`, the command you ran, and the error text. Remove tokens, personal information, and lab content you are not permitted to share. Use the support channel provided by your organisation.
