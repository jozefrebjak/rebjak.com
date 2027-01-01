---
title: 'Trying Detour instead of Termius, with a YubiKey'
description: "After years with Termius, I'm trying Detour, an open-source SSH client. To log in with a YubiKey on a Mac, I built ssh-touch-agent and sent two fixes to Detour."
pubDate: 2027-01-01T12:00:00
tags: ['macos', 'ssh', 'yubikey', 'fido2', 'detour', 'open-source', 'security']
draft: false
lang: en
---

I've used Termius at work for years and haven't had any bad experiences with it. According to its [docs](https://docs.termius.com/security/encryption-overview), it encrypts data end to end. But with the rise of AI, I've been reading about data breaches more and more often, and it bothers me that I don't know where my credentials actually are. I want to decide where they're stored and be able to see the code that handles them.

A colleague at work is testing [Detour](https://detourssh.com) and recommended it to me. It's an open-source SSH client under the AGPL-3.0 license. Being open source doesn't make an app secure by itself. But I can read the code, and when something doesn't work, I can try to fix it.

I log in to my servers with a YubiKey. To make that work in Detour on a Mac, I built a small tool called **ssh-touch-agent** and sent two fixes to Detour.

## First impressions of Detour

I'm trying version 0.7.3 on macOS. Detour also runs on Windows, Linux and iOS, and the Android version is in beta.

<a href="/images/blog/detour-hosts.webp" data-lightbox>
  <img src="/images/blog/detour-hosts.webp" alt="Detour with a list of servers in Production and Staging groups, demo data" width="2200" height="1200" loading="lazy" style="display: block; width: 100%; height: auto; margin: 2rem 0; border-radius: 12px; cursor: zoom-in;" />
</a>

I like that it doesn't need an account. It syncs through a Git repository or a shared folder of my choice, encrypted end to end. Teams work the same way, and you can set who has access to each server, key or snippet.

<a href="/images/blog/detour-terminal.webp" data-lightbox>
  <img src="/images/blog/detour-terminal.webp" alt="Terminal in Detour after logging in to an Ubuntu server, with the output of uptime and df, demo data" width="2200" height="1200" loading="lazy" style="display: block; width: 100%; height: auto; margin: 2rem 0; border-radius: 12px; cursor: zoom-in;" />
</a>

What I miss is native support for FIDO2 keys. Termius [has it](https://docs.termius.com/keychain/ssh-keys-and-certificates), including a prompt to touch the key. Detour is a young project (the repository dates from October 2026), so I didn't expect it to have everything.

## A YubiKey on a Mac

I use `ed25519-sk` keys. The private key is tied to the YubiKey and can't be copied off it. The key file on disk isn't enough to log in on its own, and I don't want to give that up just to try a new client.

Detour can't import `-sk` keys, but it can use ssh-agent. On a Mac, I ran into two problems:

- the ssh-agent that comes with macOS can't sign with hardware keys,
- nothing shows that the key is waiting for a touch, so the YubiKey blinks and the app looks stuck.

The agent from Homebrew's OpenSSH takes care of the first one. For the second, I needed something of my own.

## ssh-touch-agent

When I log in to macOS, the tool starts the agent from Homebrew and loads the keys I've chosen. When one of them is waiting for a touch, it shows a full-screen prompt. If the key needs a PIN, it asks for that first.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 1rem; max-width: 680px; margin: 2rem auto; align-items: start;">
  <a href="/images/blog/ssh-touch-agent-touch-en.webp" data-lightbox>
    <img src="/images/blog/ssh-touch-agent-touch-en.webp" alt="ssh-touch-agent prompt: Touch your security key" width="800" height="1036" loading="lazy" style="display: block; width: 100%; height: auto; border-radius: 9% / 7%; cursor: zoom-in;" />
  </a>
  <a href="/images/blog/ssh-touch-agent-pin-en.webp" data-lightbox>
    <img src="/images/blog/ssh-touch-agent-pin-en.webp" alt="ssh-touch-agent prompt: Enter your key&#39;s PIN" width="800" height="1084" loading="lazy" style="display: block; width: 100%; height: auto; border-radius: 9% / 7%; cursor: zoom-in;" />
  </a>
</div>

The prompt is also a check. If it appears when I'm not connecting anywhere, something else is asking for a signature and I don't touch the key.

The signing is still done by OpenSSH and the key itself. The tool only starts the agent, loads the keys and shows the prompts, so it also works in other apps that use ssh-agent.

To install it:

```bash
brew install openssh
git clone https://github.com/jozefrebjak/ssh-touch-agent.git
cd ssh-touch-agent
bin/ssh-touch-agent install
```

Then add a key and try signing with it:

```bash
ssh-touch-agent add ~/.ssh/id_ed25519_sk
ssh-touch-agent test
```

If the command isn't found, add `~/.local/bin` to your `PATH`. In Detour, I then set the server to log in with ssh-agent.

There are downsides. Every app I open after installing it uses this agent, so my other keys have to be added to it too. macOS updates don't cover it, so I have to run `brew upgrade openssh` regularly.

## Two YubiKeys

I have two YubiKeys, a main one and a backup. The public keys of both are on my servers, so I can still get in if the main one gets lost or breaks.

In Termius I only use the main one. When I want to use the backup, I connect by hand with `ssh` in a terminal and specify the key in the command. That has bothered me for a while.

An agent should make this easier, because it can hold both keys at once. But when the first YubiKey in the list wasn't plugged in, Detour gave up with "Agent failure" and never tried the second. With the same agent, `ssh` moves on to the next key. Until the fix is in Detour, the workaround is to load only the key I have with me.

## What I sent to Detour

I reported the problem with two keys in [issue #38](https://github.com/INotSleep/Detour/issues/38) and sent a fix in [PR #39](https://github.com/INotSleep/Detour/pull/39). When one key can't sign, Detour tries the next.

The second fix has nothing to do with YubiKeys. I'm used to ending SSH sessions with Ctrl+D, but the tab in Detour often stayed open even when the last command had succeeded. OpenSSH sends the exit status after the end of the output, and by then Detour had stopped reading. I described it in [issue #40](https://github.com/INotSleep/Detour/issues/40), and the fix is in [PR #41](https://github.com/INotSleep/Detour/pull/41).

After a failed command, the tab stays open on purpose. In issue #40 I'm asking whether it could close in that case too.

Both fixes were written with the help of AI, and I tested them in Detour myself. They're now waiting for the author. In [discussion #42](https://github.com/INotSleep/Detour/discussions/42) I also asked whether native FIDO2 support is something the author would want in Detour, and offered to help with testing.

## What's next

I haven't switched for good. I'm still trying Detour out. If you want control over where your data syncs and don't mind a young project, give it a try. If you need a YubiKey to work without extra setup, Termius supports it directly.

ssh-touch-agent is useful if you have a Mac, a FIDO2 key and an app that can use ssh-agent. If you only use SSH in a terminal, `ssh` from Homebrew may be all you need. The details are in the README.

<a class="repo-card" href="https://github.com/jozefrebjak/ssh-touch-agent" target="_blank" rel="noopener">
  <span class="repo-card__mark" aria-hidden="true">
    <svg viewBox="0 0 16 16" fill="currentColor"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z"/></svg>
  </span>
  <span class="repo-card__body">
    <span class="repo-card__name">jozefrebjak/ssh-touch-agent</span>
    <p class="repo-card__desc">YubiKeys and other FIDO2 keys for SSH in macOS apps, with a full-screen prompt when the key is waiting for a touch or a PIN.</p>
    <span class="repo-card__meta">
      <span class="repo-card__tag">MIT</span>
      <span class="repo-card__tag">sh / JXA</span>
      <span class="repo-card__tag">macOS</span>
    </span>
  </span>
  <span class="repo-card__cta">View on GitHub →</span>
</a>

---

If you use a YubiKey for SSH in a different way or have your own experience with Detour, let me know on [LinkedIn](https://www.linkedin.com/in/jozefrebjak/) or [GitHub](https://github.com/jozefrebjak).
