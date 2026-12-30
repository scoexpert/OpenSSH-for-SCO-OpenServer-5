# OpenSSH for SCO OpenServer 5

A current ssh server and client for OpenServer. Today's ssh clients connect to it without any old options, and you can use `ssh`, `scp` and `sftp` from the SCO machine as well.

This is OpenSSH 10.7p2a: OpenSSH 10.7p2 with a security correction for OpenServer, packaged by SCO Expert and tested on OpenServer 5.0.5, 5.0.6 and 5.0.7. OpenSSL 3.5.10 is built in, so you don't need to install it.

> **If you have 10.7p2, 10.6p2 or 10.5p1 from us, please update.** In those versions another user of the same SCO machine could read what you type in an ssh session. See [What's new](#whats-new).

**[Download OpenSSH 10.7p2a](https://github.com/scoexpert/OpenSSH-for-SCO-OpenServer-5/releases/latest)** · [Step-by-step guide](https://scoexpert.com/guides/openssh-sco-openserver-5/) · [More SCO OpenServer 5 binaries](https://scoexpert.com/guides/sco-openserver-5-binaries/)

## Before you start

- **Keep a console open.** Use the machine's own screen or the virtual machine's console, in case you need a way back in.
- **An entropy service must be running.** OpenServer 5.0.7 starts one itself. On 5.0.5 and 5.0.6, set up prngd as in our [guide to preparing them](https://scoexpert.com/guides/openssh-sco-openserver-5-0-5/), which also lists the updates those systems need. To check, `ls -lL /etc/egd-pool` should show the file.

## Install

As root, in an empty directory on the SCO machine, download the package with [our curl](https://github.com/scoexpert/curl-for-SCO-OpenServer-5):

```sh
/usr/local/bin/curl -LO https://github.com/scoexpert/OpenSSH-for-SCO-OpenServer-5/releases/download/v10.7p2a/openssh-10.7p2a-vols.tar.gz
gunzip -c openssh-10.7p2a-vols.tar.gz | tar xf -
```

If you already have our OpenSSH, go to [Update from an older version](#update-from-an-older-version). Otherwise:

```sh
/etc/custom -i -z `pwd`/openssh-10.7p2a-vols -p Scoexpert:OPENSSH
/etc/custom -v strict -p Scoexpert:OPENSSH
```

The second command should report 0 discrepancies. Nothing is running yet. Start the server on port 2222, next to any ssh server you already have:

```sh
/usr/local/sbin/openssh-setup --port 2222 --start
```

It checks the port and the settings, starts the server, and sets it to start at boot. Then log in from another machine:

```sh
ssh -p 2222 user@scobox
```

If nothing else uses port 22, you can give `--port 22` instead.

### Replace SCO's own ssh server

When you're happy with it on port 2222, move it to port 22. Run this from the console:

```sh
cp -p /etc/default/tcp /etc/default/tcp.pre-openssh
sed 's/^SECURESHELL=YES/SECURESHELL=NO/' /etc/default/tcp > /tmp/t && cp /tmp/t /etc/default/tcp
kill `ps -ef | awk '$8 == "/etc/sshd" { print $2 }'`
/usr/local/sbin/openssh-setup --port 22 --start
```

Log in from another machine before you close the console. The machine has a new host key, so ssh will warn you about it the first time.

To go back to SCO's server:

```sh
/usr/local/sbin/openssh-setup --port 2222 --start
cp -p /etc/default/tcp.pre-openssh /etc/default/tcp
su root -c '/usr/bin/sd sshd < /dev/console > /dev/console 2>&1'
```

## Update from an older version

This works from 10.7p2, 10.6p2 and 10.5p1. Your host keys, settings and port are kept, and sessions that are already open carry on. Close those and log in again, because the correction applies to new sessions.

**If you installed the package**, install the new one the same way:

```sh
/etc/custom -i -z `pwd`/openssh-10.7p2a-vols -p Scoexpert:OPENSSH
```

`custom` asks you to confirm the upgrade. Answer `i`. If the server was running, it starts again by itself.

**If you unpacked the archive by hand**, stop the old server and move its files aside first. New logins won't work until the last step, so keep this session open:

```sh
D=`pwd`
kill `cat /usr/local/etc/sshd.pid`
cd /usr/local
for f in bin/scp bin/sftp bin/ssh bin/ssh-* sbin/sshd etc/moduli \
    libexec/sftp-server libexec/ssh-* libexec/sshd-* \
    share/man/man1/scp.1 share/man/man1/sftp.1 share/man/man1/ssh* \
    share/man/man5/moduli.5 share/man/man5/ssh* \
    share/man/man8/sftp-server.8 share/man/man8/ssh*
do
    d=openssh-old/`dirname $f`
    [ -d $d ] || mkdir -p $d
    mv $f $d
done
/etc/custom -i -z $D/openssh-10.7p2a-vols -p Scoexpert:OPENSSH
/usr/local/sbin/openssh-setup --port 22 --start
```

Use the port your old server was on. Log in from another machine before you close the session. If you tried to install first, clear that attempt with `/etc/custom -p Scoexpert:OPENSSH -r`.

## What's new

In 10.7p2a:

- **Security correction.** Another user logged in to the same SCO machine could open the terminal of an ssh session and read what was typed, passwords included. It could not be done from the network. The terminal now belongs to the user and is closed to everyone else.
- Each session now runs as the user who logged in. Before, part of it kept root's rights.
- ssh logins show up in `who`.
- Connection sharing (`ControlMaster`) works.
- The socket files that ssh makes for sharing and forwarding are closed to other users.
- `GatewayPorts` and `AllowStreamLocalForwarding` can be turned on again. 10.7p2 forced them off. As in standard OpenSSH, `AllowStreamLocalForwarding` is on unless you turn it off.

`sshd -V` still says 10.7p2, because that is the OpenSSH version. `custom` shows 10.7p2a.

In 10.7p2:

- The fixes in OpenSSH 10.7, including its security fixes. The [OpenSSH release notes](https://www.openssh.com/releasenotes.html) list them.
- `ssh-keygen` now makes an ECDSA key unless you ask for another type. The keys you already have keep working.
- The update adds one more host key, of a new kind (`ssh-mldsa87-p384`). Your existing host keys stay the same.

If you still have 10.5p1 or older, please update. In those versions port forwarding can run with root's rights on OpenServer (CVE-2026-106589).

## Logging in

- **Passwords** work for ordinary users.
- **Root** can't log in with a password, which is OpenSSH's normal rule. Put your public key in `/.ssh/authorized_keys`, or set `PermitRootLogin yes` in `/usr/local/etc/sshd_config` and run `/usr/local/sbin/openssh-setup restart`.
- **Existing keys** keep working, whether RSA, ECDSA or Ed25519.

## Look after it

```sh
/usr/local/sbin/openssh-setup status
/usr/local/sbin/openssh-setup restart
```

What the package did when it was installed is in `/var/adm/openssh-ccs.log`.

## Remove

```sh
/etc/custom -p Scoexpert:OPENSSH -r
```

Run it from the console. It refuses if you are logged in through this ssh server, so that you can't lock yourself out. Your host keys and settings stay.

## Good to know

- **Licensing:** SCO's own ssh server counts each login against the system's user licence. This one doesn't. Consider what that means for your licence.
- **If logins stop working:** the server stops if the entropy service fails. Check that `/etc/egd-pool` is there, then run `/etc/init.d/openssh start`.
- **After several wrong passwords**, the server ignores that address for a short while.
- **`IPQoS`:** leave this setting out, or set it to `none`. OpenServer can't handle the other values.
- **Not tested:** hardware security keys, smart cards and `ssh-agent`.
- **The small ed25519-only build** is still available with the [earlier release](https://github.com/scoexpert/OpenSSH-for-SCO-OpenServer-5/releases/tag/v2.0.0).

## Source

`openssh-10.7p2a-source.tar.gz` on the [release page](https://github.com/scoexpert/OpenSSH-for-SCO-OpenServer-5/releases/latest) has the original source of OpenSSH, OpenSSL and zlib with our four small changes. The changes, and how it was built, are also in [sco](sco/README).

## Licence

OpenSSH is free to use and share under its own [BSD-style licence](LICENCE). OpenSSL is under the Apache License 2.0.
