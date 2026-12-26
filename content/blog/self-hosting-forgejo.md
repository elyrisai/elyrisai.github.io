+++
title = "i moved my git repos to forgejo"
date = 2026-12-23T11:00:00+05:30
draft = true
tags = ["selfhosting", "forgejo", "git", "nixos"]
summary = "setting up my own git forge, moving repos over ssh, and why it feels nice to own my history."
+++

i've been wanting to self-host my git repos for a while, and i finally set up [Forgejo](https://forgejo.org/). it's a lightweight, community-run git forge (a fork of Gitea), and honestly it's been really pleasant.

the setup was way less painful than i expected. i ran it on my server, put it behind my reverse proxy, and pointed a subdomain at it. after that it's just… a git website. repositories, issues, pull requests, releases, all the stuff you'd expect. being able to use it with plain `git` over SSH is the best part — i don't feel locked into anything.

moving repos over was mostly changing the remote:

```sh
git remote set-url origin git@git.example.com:sai/sudoku.git
git push -u origin main
```

i still have some public projects on Codeberg because i like having them out in the open, and i'm not trying to force everyone onto my tiny server. but for my own stuff, having a home base is really nice. my repos, my rules, no surprise UI changes, no wondering who's reading what.

a few things i'm still figuring out:

- **backups.** this is the big one. i'm dumping the database and repos regularly, and i should probably test restoring them instead of just assuming it works.
- **CI runners.** Forgejo Actions looks nice, but i haven't set one up yet. one thing at a time.
- **updates.** self-hosting means i'm the sysadmin now, so i need to actually keep an eye on it.

i know self-hosting isn't for everyone, and that's fine. but if you already have a server and a bit of curiosity, it's a fun thing to own. plus it pairs very nicely with NixOS — the whole thing lives in my config, which means reinstalling it is basically copy-paste.
