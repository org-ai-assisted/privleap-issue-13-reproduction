# Reproduction of Kicksecure/privleap#13

Evidence that the privleap `[persistent-users]` atomic config-reload discard
(https://github.com/Kicksecure/privleap/issues/13) is real and reproduces during a
**Qubes-Whonix-Workstation-18 template build**.

This is an AI-assisted test reproduction. The package change used to re-expose the bug is
**temporary** and not shipped (see below).

## What the log shows

`qubes-whonix-workstation-18-build.log` (full build log; terminal color codes stripped, all
content and paths retained).

At build line 50559 the privleap postinst runs `privleapd --check-config`. In the one check:

- a missing `debian-tor` account referenced by several actions' `[allowed-users]` / `TargetUser`
  is a non-fatal **WARNING** (the entry is skipped, loading continues), and
- the missing `tb-updater` account referenced by `[persistent-users]` is a fatal **error** that
  aborts the whole parse:

```
++ privleapd --check-config
+ config_check_result='__init__: WARNING: PrivleapAction: Account 'debian-tor' specified by field 'TargetUser' of action 'tor-verify-config' does not exist.
  ... (further debian-tor WARNINGs, non-fatal) ...
/usr/lib/privleap/conf.d/tb-updater.conf:5:error:Requested persistent user account 'tb-updater' does not exist'
+ '[' false = true ']'
+ reload_privleapd_config_maybe
+ deb-systemd-invoke reload privleapd.service
/usr/sbin/policy-rc.d returned 101, not running 'reload privleapd.service'
```

The asymmetry (WARNING for `[allowed-users]`, fatal error for `[persistent-users]`) is exactly
what issue #13 Option A proposes to remove.

## How it was reproduced

- Build: `dm-qubes-template-build --repo local --flavor whonix-workstation-18` (qubes-builderv2
  docker executor). Build exit code 0.
- Packages installed from a local apt repo in which `tb-updater`, `sdwdate` and `systemcheck`
  create their accounts in **postinst only** -- the `preinst adduser` was reverted, so the
  accounts do not exist when the conf.d dpkg trigger validates them. This re-creates the
  packaging-order collision #13 describes. The revert is temporary/test-only.
- The reverted `tb-updater 3:48.6-1` is confirmed installed from the local repo
  (`file:///mnt-local-repo/kicksecure`, build line 42423 / unpack line 49181).

## Impact observed

- **Tor Browser still installs.** `tb-updater` drops privileges with `setpriv` (not privleap) and
  its conf declares no action, so the TB install is not blocked (download + Sequoia-PGP verify +
  extract succeed, build lines ~53177-53220).
- **The harm is the atomic cross-package amplifier.** One not-yet-created account (`tb-updater`)
  makes the parse fail-closed and discards the ENTIRE reload, so every other package's valid
  privleap config is dropped too, until the next successful reload:

  | package | privleap actions dropped |
  |---|---:|
  | systemcheck | 65 |
  | tor-control-panel | 10 |
  | sdwdate | 8 |
  | helper-scripts | 5 |
  | anon-gw-anonymizer-config | 5 |
  | desktop-config-dist | 4 |
  | setup-dist (done) | 3 |
  | user-sysmaint-split | 2 |
  | uwt | 1 |
  | **total** | **~103 across 10 packages** |

- Benign for the final booted image: at boot privleapd re-parses conf.d, by which point all
  accounts exist and the reload succeeds. The window of absent config is the build and any live,
  not-yet-rebooted install/upgrade.

## Non-Qubes note

The same reverted packages in a non-Qubes Whonix VM image build did **not** surface the error in
the build log: there the conf.d trigger's `privleapd --check-config` runs after the accounts are
created, so validation passes. The collision shows in the Qubes template build's install order.
