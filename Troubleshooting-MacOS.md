• Everything is broken after an OS upgrade:

Check whether the upgrade overwrote/reverted `/etc/bashrc`; it needs to have a block enabling the nix system, based on how you installed it. If you used to Determinate Systems installer, you can try something prepending something like this to the contents of `/etc/bashrc`:
```
# Nix
if [ -e '/nix/var/nix/profiles/default/etc/profile.d/nix-daemon.sh' ]; then
    . '/nix/var/nix/profiles/default/etc/profile.d/nix-daemon.sh'
fi
# End Nix
```