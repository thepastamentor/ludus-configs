Uses https://github.com/professor-moody/ludus_litterbox_role

1. Add the role to your Ludus server

```
ludus ansible roles add professor-moody.ludus_litterbox
```

2. Save the config and set it

```
ludus range config set -f litterbox-range.yml
```

3. Deploy

```
ludus range deploy
```

If you want to inspect while it's running
```
# Watch the deployment logs live
ludus range logs -f

# Check status
ludus range status
```
