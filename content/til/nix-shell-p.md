+++
title = "nix-shell -p gives you a temporary package"
date = 2026-12-22T10:00:00+05:30
tags = ["nix", "linux"]
summary = "run a tool once without adding it to your system profile."
+++

Need a tool for one command without installing it permanently? nix-shell fixes this!

```sh
nix-shell -p ripgrep --run "rg TODO ."
```

even run models with ollama (yes, i don't think no one does that.):

```sh
nix-shell -p ollama
ollama run qwen2.5:3b
```

that's very cool! with flakes enabled, `nix shell nixpkgs#ollama` does the same thing.
