+++
title = "find slow boot services with systemd-analyze blame"
date = 2026-12-24T10:00:00+05:30
tags = ["linux", "systemd"]
summary = "a quick way to see which services are slowing down boot."
+++

When boot feels slow, check which units took the most time:

```sh
systemd-analyze blame
```

For the overall timeline:

```sh
systemd-analyze critical-chain
```

Then disable anything you don't actually need with `systemctl disable`.
