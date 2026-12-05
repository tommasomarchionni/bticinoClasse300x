# Why this fork exists

This is [tommasomarchionni](https://github.com/tommasomarchionni)'s fork of
[fquinto/bticinoClasse300x](https://github.com/fquinto/bticinoClasse300x),
made to have a working rooted image for a BTicino Classe 300X13E (model
344642, hardware revision 3.0, firmware 1.7.19) after the stock legacy
builder produced a firmware whose SSH stopped answering shortly after boot.

## The problem

Flashing with the unmodified `legacy/main.py` produced the known symptom
described in upstream
[issue #66](https://github.com/fquinto/bticinoClasse300x/issues/66) and
[issue #52](https://github.com/fquinto/bticinoClasse300x/issues/52):

- Right after boot, `ssh root2@<unit-ip>` reached dropbear far enough to
  negotiate a host key, but a modern OpenSSH client refused it
  (`no matching host key type found. Their offer: ssh-rsa`) — the factory
  dropbear has no persistent host key and the one it generates is
  `ssh-rsa` (SHA-1), which OpenSSH 8.8+ no longer offers by default.
- A short time later, the same command returned
  `Connection refused`: nothing was listening on port 22 any more.

As found by **thronsano** and **Nicolas78240** in issue #66 (credited in
[`patches/ssh/c300x-ssh`](patches/ssh/c300x-ssh)): the native `bt_daemon`
calls `hal_stopSSH()` (which runs `/etc/init.d/dropbear stop`) a few
minutes after boot whenever `conf.xml` has no `<abil_ssh>1</abil_ssh>` in
`<servizi>` — which is the default, and gets rewritten by MyHOME Suite
anyway, so it is not a config you can just add once and keep. The builder's
own `rc5.d/S98dropbear` link to that same factory script gives `bt_daemon`
exactly the process it knows how to kill.

The same open upstream issue already had a tested, unmerged fix for this —
[PR #77](https://github.com/fquinto/bticinoClasse300x/pull/77) — which this
fork adopts.

## The fix

`legacy/main.py` (`enable_dropbear`) no longer links the factory
`/etc/init.d/dropbear`. Instead it installs
[`patches/ssh/c300x-ssh`](patches/ssh/c300x-ssh) as `rc5.d/S99c300x-ssh`,
which:

- starts a second, independent `dropbear` with its own pidfile, so
  `bt_daemon`'s `stop` call against the factory pidfile never reaches it;
- generates ECDSA and RSA host keys once, into the persistent partition
  (`/home/bticino/cfg/extra/dropbear`, falling back to a volatile path if
  that is not writable), so the host fingerprint is stable across reboots
  and a modern OpenSSH client accepts it with no extra flags;
- runs a loop that restarts dropbear within 10 seconds whenever nothing is
  listening on port 22, so even an unrelated future reboot or a stop from
  anywhere else recovers on its own.

On top of that, this fork also makes the builder fail loudly instead of
silently: `get_ssh_key`, `set_ssh_key`, `setup_ssh_key_rights`,
`enable_dropbear` and the final move of the built `.fwz` out of the temp
folder used to run every `cp`/`mv`/`ln`/`chmod` with `check=False` and print
`✅` regardless of the outcome — a build with a missing key, a failed mount
or a filesystem layout that did not match could silently produce an image
with no working SSH at all. Each of those steps now verifies its actual
result (by hash for the key files, by existence for the output firmware)
and raises instead of lying about success. The factory dropbear's
blank-password flag (`-B`, in the stock `/etc/default/dropbear`) is also
removed, and password login over SSH is disabled entirely (`-s`) once a
real key has been verified installed — the chosen root password then only
protects local/console login, not SSH.

## How to log in

The RSA **user** key still needs the SHA-1 signature OpenSSH no longer
offers by default (dropbear 2017.75 only verifies `ssh-rsa`); the **host**
key is ECDSA and needs nothing extra:

```sh
ssh -i bticinokey -o PubkeyAcceptedAlgorithms=+ssh-rsa root2@<unit-ip>
```

## Status

Built and verified offline (static checks, a full end-to-end build, byte-
level inspection of the resulting image's files/permissions/symlinks, and a
sandboxed behavioral test of the watchdog logic recovering a killed
dropbear within seconds) on 2026-12-05, then flashed and in day-to-day use
on the reporter's own unit. Not tested on any other hardware revision or
firmware version than the one above; not merged upstream.
