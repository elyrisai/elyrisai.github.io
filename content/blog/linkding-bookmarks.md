+++
title = "linkding: bookmarks that belong to me"
date = 2026-08-07T19:40:00+05:30
tags = ["selfhosting", "linkding", "privacy"]
summary = "self-hosting a tiny bookmark manager and finally taming my browser bookmarks."
+++

my bookmarks have always been a mess. half of them live in browser sync, a bunch are just tabs i refuse to close and blame browsers for eating loooots of RAM. selfhosted browser bookmarks felt like an easy first thing to bring under my own roof.

enter [Linkding](https://github.com/sissbruecker/linkding). it's a small self-hosted bookmark manager that does exactly what i need and not much more: save a link, tag it, search it, done. the UI is clean and fast, and it has a browser extension plus a bookmarklet so saving stuff takes one click.

i imported my exported bookmarks as an HTML file, added a few tags, searching by tag is surprisingly satisfying:

it runs alongside others services on my server, and it's tiny. like, "i forget it's even running" tiny. i just back up its data directory/database along with everything else and it's done.

if you're looking for a low-stakes first self-hosting project, Linkding is a solid pick. it's small enough that it won't scare you, and useful enough that you'll actually open it every day.
