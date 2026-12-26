+++
title = "nixos"
date = 2026-06-16T22:10:00+05:30
tags = ["nixos", "linux", "nix"]
summary = "a casual update on daily driving nixos, it's pros and cons etc."
+++

i've been daily driving NixOS for a while now, and the thing i still can't get over is that my entire system pretty much lives in a config file. install a package, enable a service, change a setting — it all goes into `configuration.nix` (or a few files if i'm feeling organized), and then i run:

### here i figured some pros about nixos:

- **Declarative configuration**: Your entire operating system can be described in configuration files. Instead of manually configuring everything, you declare what you want.

- **Extremely customizable**: system services, networking, fonts, audio, development tools and boot configuration, almost everything can be controlled.

- **The nix-store**: I really like it's concept. like, different projects can use different dependency versions without constantly fighting over system-wide packages.

- **Rollbacks**: Broken an update? You can boot into an older system generation.

- **Reproducible environments**: The same dependencies can be recreated on another machine.


### cons of NixOS

- steep learning curve: nix language, derivations, Flakes, overlays, modules and the package ecosystem take time to understand. I get overwhelmed by it!

- debugging can be painful: Error messages can be confusing, especially when dealing with deeply nested Nix expressions.

- Not everything works out of the box: Some applications expect conventional filesystem paths, FHS environments or mutable directories.

- Documentation can be fragmented: NixOS options, Nix language documentation, community tutorials and third-party examples don't always align.
- Configuration complexity grows: A modular setup can become difficult to maintain if you over-engineer it.

- Disk usage: Multiple generations and old package versions can consume considerable storage. but that's what you want :) why let the storage waste keeping it empty.


haha, just `nixos-rebuild switch` boom. new system. no clicking through settings or hunting down a random installer script.

the best part is probably rollback. if an update breaks something, i can boot into an older generation and carry on like nothing happened. that alone has saved me more times than i'd like to admit. my confidence in changing stuff is way higher when i know i can just go back.

flakes took me a bit to wrap my head around. cause I'm dumb and started using without even knowing what it is! they still feel a little extra sometimes, but pinning everything together and sharing configs between machines is really nice once it clicks. `nix shell nixpkgs#something` is also a tiny superpower — try a tool once, then forget about it without stuffing my profile full of junk.

it's not all smooth sailing though. the nix language is weird, error messages can be mysterious, and half the time i'm searching options for something that feels like it should be obvious. but honestly? it's been fun learning. i've broken my system, fixed it, and learned a bit more about how linux works underneath.

if you're thinking about trying NixOS: don't start by rewriting everything. get a basic config working, keep a backup, and just add stuff slowly. check out [nixwebring](https://nixwebr.ing), there's lot of people with their config shared. it's a lot more chill that way.
