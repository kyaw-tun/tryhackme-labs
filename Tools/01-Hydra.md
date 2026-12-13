# Hydra

> **Tool:** [Hydra](https://github.com/vanhauser-thc/thc-hydra)
> **Practiced on TryHackMe Room:** [Hydra](https://tryhackme.com/room/hydra)

This write-up covers the basic functions of Hydra and how I understand using them. Flags are not included.

## Introduction

Hydra is a brute-forcing tool. Unlike `John the Ripper` and `Hashcat`, which crack passwords offline, Hydra performs its cracking online, directly against a live service. I used to confuse all three tools when I started out, but not anymore.

Hydra supports many protocols: FTP, SSH, HTTP, and others.

Here are the basic examples:

```text
# FTP
hydra -l <username> -p <password> ftp://<Machine-IP>

# SSH
hydra -l <username> -p <password> ssh://<Machine-IP>
```

A few notes on the flags:

- `-l` specifies a single username. For a list of usernames, `-L` is used instead.
- `-p` specifies a single password. For a list of passwords, `-P` is used instead.

In most cases, that covers the basics. In the CTF rooms I have done, Hydra usage is mostly limited to FTP and SSH. Some rooms, however, involve HTTP login forms, which are more involved.

Here is an example:

```text
hydra -l <username> -P <wordlist> MACHINE_IP http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -V
```

- `-V` enables verbose output, listing every password attempt.

The tricky part is `/:username=^USER^&password=^PASS^:F=incorrect`. The first `/` is the path to the login form on the web server, which changes depending on the site and the endpoint the form is served from.

`username=^USER^&password=^PASS^` is the format in which the form submits the credentials, which also varies depending on how the site's form fields are named. `F=incorrect` is the failure condition, a string that appears on the page only when the login fails, which Hydra uses to tell a failed attempt from a successful one.

## Using Hydra

The task involved two simple objectives: retrieving a flag from a login page on port 80, and retrieving a flag through SSH. The username was given in both cases.

For the first flag:

```text
hydra -l <username> -P <wordlist> MACHINE_IP http-post-form "/login:username=^USER^&password=^PASS^:Your username or password is incorrect." -V
```

For the second flag:

```text
hydra ssh://<MACHINE_IP> -l <username> -P <wordlist> -V
```

## Conclusion

When I first did this room, I was already familiar with `John the Ripper`, but not with Hydra or Hashcat, and I found both somewhat intimidating. I completed the room and made a note to write it up later, and four months on, I am finally doing so. FTP and SSH brute forcing come easily to me now, but HTTP POST form brute forcing still gives me some trouble, which I think comes down to a lack of practice with it. Even while redoing this write-up, I made a couple of mistakes: I forgot to include `/login` in the path, and I did not copy the failure message correctly at first. I got both right on a second attempt.
