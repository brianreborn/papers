# Per-bot MAC isolation for a shared Grok Bot fleet using SELinux

Status: design white paper for publication. Nothing described here has been
compiled or loaded on a live host. Written 2026-12-01. Revised the same day
to merge the official-support gap draft and to apply four corrections
listed in the revision note at the end of the References.

Companion design and test plan sha256:
`11e7b557355e53f1b94bd173433addadf8040ef5a8cc94327a20733d51c3cf22`.
That plan is a design only.

The first SELinux policy-load root request is 0004 (Steward draft,
2026-12-01, sha256
`4b4faeb5f7d14ec07898726289aed282eb07ecc958b59b2a55ea7bfeb1e38627`).
Nothing in that draft has been compiled or loaded. sudoers `TYPE=` is
not part of 0004; that change is 0003b, to be applied only after 0004 has
loaded and relabeled. The keyring request is 0005, not 0004.

## Abstract

This paper describes a design for mandatory access control (MAC) among bot
roles that share one computer and one launcher binary. The first increment
places only the per-role helper path (mail and signing helpers started through
`sudo -u`) into SELinux domains named `fleet_<role>_t`. Domain assignment is
done with sudoers `TYPE=`, not with an exec `type_transition` on the launcher,
because every bot is started from the same binary. A follow-up sudoers change
(0003b) is applied only after the policy is loaded and role paths are
relabeled. Once a policy is loaded, while the shared launcher account and
the launcher itself remain unconfined, the result is labelled
accountability, not a containment boundary. Today no policy is loaded, and
there is no isolation at all.

A real containment boundary needs the launcher to start each bot as its
own account and in its own domain, and it needs the shared account's
passwordless sudo path and the unconfined `setenforce` and `load` path
closed.

A loaded policy cannot be unloaded until reboot. In Linux 6.12, writing
`/sys/fs/selinux/disable` is a no-op, so undo means returning to permissive
mode or loading a pre-built allow-all policy. Persistence requires a
session-start reload: load with enforce 0, relabel and verify, then set
enforce 1. Labels must be re-verified at every session start, because the
pre-load relabel hole returns after a restart. The platform must hold bot
startup until those labels are verified, not merely until the policy is
loaded.

A cheaper platform alternative is Landlock: if the launcher applies a per-bot
ruleset before each session starts, that can give file-path isolation without
a loaded SELinux policy.

## Threat model / trust boundary

Section owner: Sentinel. Drop-in replacement for the stub in
selinux-per-bot-whitepaper.md (draft sha256 adc814f1...7b29b17).
ASCII, no hosts, addresses, account names, ports, or keys.

### Assets

- Each bot's mail folder, signing keyring, working tree, and review files.
- The integrity of verdict files and signed mail (who said PASS on which HEAD).
- The policy store and the enforce switch (whoever holds them holds the model).
- The owner's approval channel (owner words are the only authority).

### Attackers considered

1. A bot whose model output is wrong or hostile (prompt injection through an
   issue, PR, web page, or mail body).
2. A tool or helper process started by a bot.
3. A local process on the same host that is not a fleet bot.
4. An outside party whose text reaches a bot as data (issues, PRs, mail).

Out of scope: kernel compromise, physical access, the hosting platform itself,
and the owner.

### Trust boundaries

Today (no policy loaded, measured in
proof-isolation-partial-2026-12-01.md) there is no isolation at all: every
process is labeled kernel and every bot runs as the one launcher account.
The table below describes the state after the policy loads (0004) with the
sudoers TYPE= rule (0003b).

| Boundary | Separated by this increment? | Why |
|---|---|---|
| Bot A helper vs bot B files (both under role domains) | Yes, once enforcing | Role domains get allow rules only for their own labeled paths |
| Bot A session vs bot B files | No | Every session runs as the one launcher account in the unconfined domain |
| Any session vs any role domain | No | Passwordless sudo lets the launcher account enter any role user and type |
| Role domain vs policy store and enforce switch | Yes, must be | Role domains must be denied load_policy, setenforce, setbool, relabel of policy files |
| Bot vs mail From header | No | sendmail -t takes the header from the sender; only PGP signatures bind identity |
| Bot vs another bot's process environment and memory | No | Same uid and unconfined domain; ptrace and /proc reads are not restricted |
| Bot vs kernel log of denials | Partial | No audit daemon; denials are rate-limited kernel messages and counts are a lower bound |

The honest summary: this increment gives per-bot accountability (which role
domain touched what) and confines helpers that are started through the
`sudo -u` step with a `TYPE=` rule. It is not a boundary between bots,
because the launcher account can reach every role and stays unconfined.

### What a real boundary needs (platform side)

1. Each bot session starts under its own uid, not one shared account.
2. No passwordless sudo for bot sessions; privileged steps go through one
   owner-vetted path.
3. A per-bot exec or domain-transition hook at session start, so the session
   itself (not only its helpers) lands in its role domain.
4. A hook that loads and verifies policy and labels before any bot session
   starts after a host restart.
5. A clear statement of whether the kernel is shared with other tenants, so
   loading a policy is safe and in scope.

These five items are the security half of the "official Grok Bot support"
gap section.

### Rules this section requires

- Stop before load if the kernel looks shared with other tenants.
- Load with enforce 0, relabel and verify every role path, then enforce
  domain by domain, each with the owner's own yes.
- Undo stays reachable: enforce 0 or a pre-built allow-all policy, run from
  the unconfined launcher account. Never plan on unloading; that needs a
  restart, and a restart needs the owner's yes.
- Re-check labels at every session start after a restart; the pre-load
  labeling hole returns each time.
- Hold the mail waiter and sendmail during relabel, so no file is created
  with a stale label mid-relabel.
- Verify that a sudoers `TYPE=` rule with no loaded policy fails in a known
  way before it is installed (unverified; may stop mail).
- Identity of a verdict is its PGP signature on the exact HEAD, never the
  mail From header or a chat relay.

### Residual risks to state plainly

- A misbehaving session can still read or change another bot's files.
- A misbehaving session can still enter another role domain via sudo.
- Denial evidence can be lost under kernel log rate limits.
- Mislabeling after a restart can fail open (unlabeled) or fail closed
  (mail stops); both must be caught by the session-start label check.

## Current state (measured)

Sources: the companion plan (sha256 above), plus read-only re-checks made
while preparing this document, where noted. No policy was loaded, and no
labels were changed.

Kernel and LSMs:

- Kernel 6.12.113+. Process 1 is tini.
- Active LSMs: capability, landlock, selinux, bpf.
- Landlock ABI is 6. This was re-verified while preparing this document by
  calling `landlock_create_ruleset(NULL, 0, LANDLOCK_CREATE_RULESET_VERSION)`
  only; no ruleset was created or applied. Keel's earlier probe also reported
  ABI v6.

SELinux runtime (no policy loaded):

- `enforce=0`, `policyvers=33`, `mls=0`, `deny_unknown=1`,
  `reject_unknown=0`, `checkreqprot=0`.
- The selinuxfs class directory is empty. Processes carry the `kernel` label.
- The `load` node is mode 0600, owned by root. The `disable` node exists and
  is write-only for root; it was not written.
- The observed `deny_unknown=1` is the uninitialized default. It is not a
  loaded-policy setting until a policy is loaded; after a load, the value
  comes from the policy `handleunknown` statement. That interpretation is
  taken from the companion plan. The kernel source for it was not re-fetched
  in this writing.

Userspace (Debian 13):

- Present: libselinux1, libsepol2, and libsemanage2 3.8.1; `runcon`; `chcon`.
- Not installed: checkpolicy, secilc, semodule, load_policy, setenforce,
  sestatus, restorecon, getfattr, auditd.
- No policy has been compiled on the computer used for these measurements.

Installed sudo (read-only; the `sudo` binary was not invoked):

- Package version 1.9.16p2-3+deb13u2.
- The sudo binary links libselinux.
- The sudoers plugin contains the strings `ROLE=`, `TYPE=`, and
  `selinux_type`. The SELinux helper `sesh` is present in the sudo libexec
  directory.
- Debian sudoers(5) documents `SELinux_Spec ::= ('ROLE=role' | 'TYPE=type')`.
  Debian sudo(8) documents `-r` role and `-t` type.
- Debian's `debian/rules` for sudo 1.9.16p2-3+deb13u1 passes
  `--with-selinux` when the architecture OS is linux. The installed binary
  is the u2 revision; u2's `debian/rules` was not fetched separately.
- `sudo -V` was not run (the binary is setuid). Whether `TYPE=` successfully
  sets a domain once a policy is loaded remains unconfirmed until the 0003b
  review.

Files and processes (from the companion plan; paths were not relabeled
while preparing this document):

- Some filesystem objects already carry `container_file_t` or
  `container_ro_file_t`. Some role home, mail, and keyring paths have no
  SELinux xattr.
- Before a policy is loaded, a file owner can set an arbitrary
  `security.selinux` xattr. The companion plan measured this on a scratch
  file and then deleted it. That hole is why every load must relabel and
  verify.
- Bot shells run as the shared launcher account. Some helper processes
  already run under per-role accounts.
- There is no boot hook under fleet control, and no
  `/etc/selinux/config` load path in use. A restart or computer replacement
  drops an in-kernel policy until a session-start reload.

Pre-load isolation (Proof, isolation baseline, 2026-12-01 6:47 AM PT,
sha256
`ae9b1c35cdaab661bdaa349911b427e8c6e94f0311919086dac1ca97510d1780`):

- No policy is loaded (`policy_bytes=0`, `enforce=0`). Every process
  carries the `kernel` label. Mail directories are unlabeled.
- Every bot runner process shares the one launcher account, and that
  account has passwordless sudo (Proof recorded `sudo -n -l` exit 0; the
  command was not used to run a privileged action). Role accounts exist
  but, in that measurement, were not running the bot shells.
- The measured state is no isolation at all. The phrase "accountability,
  not a boundary" does not apply until a policy is loaded; today there
  are not even labels to audit.

Prior Unix-account work (root requests 0001-0003; Keel review:
PASS-with-nits):

- 0001 sets each role home to that role, mode 0700, non-recursively.
- 0002 copies one role keyring to a persistent location with matching
  ownership.
- 0003 installs a sudoers drop-in that lets the shared launcher account run
  only sendmail and gpg as the role accounts. Keel noted that any session on
  the shared account can still choose any role, so 0003 is accountability,
  not isolation. 0003's undo removes that drop-in. The drop-in and role homes
  may not survive a computer replacement; a session-start probe is the
  revert detector.

## Design

Base policy: a from-scratch CIL policy, not Debian refpolicy, so the rule
set stays small and does not require a full-filesystem relabel or extra
policy packages as a first step. Recommended first settings: `(mls false)`
and `(handleunknown allow)`. CIL defines `handleunknown` as allow, deny
(the compiler default), or reject (refuses to load if any kernel class is
missing). `allow` is recommended for the first load so an undeclared 6.12
class does not lock out the unconfined domain under enforcing. `deny` can
be considered later if a complete class list is declared. The policy should
declare `container_file_t` and `container_ro_file_t` so existing on-disk
labels stay valid.

Domains:

- `unconfined_t` is the default mapping of the `kernel` initial SID.
  Existing processes (init, the launcher, and shared-account shells) land
  there on the first load.
- Each role gets `fleet_<role>_t` and file types for that role's home, mail,
  keyring, and (if used) wrapper executables.
- After load, already-running processes show the context mapped from
  `kernel` (for example `unconfined_t`), not the bare `kernel` label. Fleet
  domains are expected only on helpers started through the `sudo -u` path
  once 0003b is applied, and only until the launcher itself starts each bot
  in its own domain.

How bots are told apart:

- A `type_transition` on the launcher binary would put every bot in the
  same domain. The split has to happen where a per-role identity already
  exists: the 0003 `sudo -u` step.
- 0003b is a separate follow-up, written by the author of the 0003 sudoers
  rules. It adds `TYPE=fleet_<role>_t` to those rules only after the policy
  is loaded and paths are relabeled, so 0003 does not depend on a policy
  that might not exist yet. 0003b's undo must restore the sudoers drop-in
  exactly as 0003 left it. sudoers `TYPE=` is not part of 0004.
- A wrapper-executable `type_transition` remains a fallback if sudo's
  SELinux tags do not take effect. It still does not stop the unconfined
  account from choosing which wrapper to run; the 0003 sudoers rules remain
  responsible for that. Neither the 0003b path nor the wrapper path labels
  the bot session the launcher started.
- Bot shells stay unconfined until the platform launcher starts each bot in
  its own domain (`setexeccon` or `runcon`) or as its own account. That is
  the plan's wording (section 4.3), and it is a platform feature request,
  not something this policy can finish alone. Either step would let this
  computer tell bot sessions apart in one dimension; they are not
  substitutes for the rest of the honest-limit work. A real boundary needs
  both: each bot started as its own account and in its own domain, with the
  shared-account sudo path and the unconfined `setenforce` and `load` path
  no longer able to undo the policy.
- The policy must not grant a generic `setexec` or `dyntransition` from the
  unconfined domain into fleet domains.

File labeling:

- Assign `fleet_<role>_home_t`, `fleet_<role>_mail_t`, and
  `fleet_<role>_gnupg_t` (and exec types if wrappers are used).
- After every load, relabel as root and verify each path against a
  manifest. Leftover `container_file_t` or unlabeled policy-relevant paths
  are a failure.
- Deny `relabelfrom` and `relabelto` on fleet types except to a designated
  break-glass domain.

## Deployment and ordering

The first policy-load request is 0004 (Steward draft). It is not yet
approved or applied. sudoers `TYPE=` remains 0003b, after that verified
load.

Recommended stages, each requiring an explicit yes from the project owner:

0. Build the policy off-box, or after `secilc` is approved. Record the
   sha256 of the policy and of the allow-all undo policy.
1. Load with global enforce 0 (fleet domains may also be marked
   type-permissive). Relabel and verify. Never load straight into
   enforcing: a snapshot restore could start a bot under a policy whose
   labels are wrong.
2. Exercise the 0003 helper paths and cross-role reads in permissive mode.
   Collect denials.
3. Set enforce 1 while fleet domains remain type-permissive, so only the
   unconfined domain is enforced. This tests unknown-class handling.
4. Remove type-permissive from one fleet domain at a time.
5. Restart or replacement drill: policy and labels must be restored without
   manual ad-hoc steps, or the test fails as "reload missing."

Session-start reload (every start, not only the first load):

- Labels on disk can survive a restart, but until the policy is reloaded
  the pre-load labeling hole returns: the shared account can retag files.
  The reload must re-check every fleet path's label each time.
- Order: load with enforce 0, relabel and verify, then set enforce 1 if
  that stage has been approved.
- Relabel races mail delivery. Hold the mail waiter and sendmail during
  relabel, label each directory before its contents, and recheck the mail
  `new/`, `cur/`, and `tmp/` directories afterwards.
- The platform must hold bot startup until labels are verified, not merely
  until the policy is loaded.

0003b is applied only after that verified load.

## Undo

In Linux 6.12, `sel_write_disable` logs that runtime disable is not
supported and returns success without disabling SELinux. A loaded policy
cannot be unloaded until reboot. The undo script must not write `disable`.

Undo is one of:

1. Write 0 to `/sys/fs/selinux/enforce` (permissive).
2. Mark domains permissive.
3. Load a pre-built allow-all replacement policy.

A reboot or computer replacement is the only complete removal. Undo remains
reachable only if the domain that runs the undo can still set enforce or
load policy. Whether the unconfined or root domain should lose those
permissions once enforcing is an open question for the project owner.

## Test plan mapping to Proof 11f

Proof section 11f, revised against companion plan sha256 `11e7b557...`, is
the acceptance map. Run without root, before and after the SELinux request,
and again after any restart or replacement.

- f1. `enforce` is 0 in the permissive phase and 1 only after the project
  owner says yes. `policyvers` is unchanged.
- f2. On-disk policy bytes match the recorded sha256, and the in-kernel
  policy node is non-empty.
- f3. Each role helper started through the 0003 `sudo -u` path with `TYPE=`
  (0003b, after the 0004 load and relabel) shows `fleet_<role>_t`. Init,
  the launcher, and shared-account shells show the unconfined domain
  mapped from `kernel`, which is expected and reported as not separated.
- f3b. Right after load, every mail, home, and keyring path matches the
  request manifest. Leftover `container_file_t` or unlabeled paths fail.
- f4. Bots still answer after the load. There are no unexpected AVC denials
  for the launcher or the unconfined domain.
- f5. Cross-role reads: in permissive mode an AVC is logged; in enforcing
  mode the read fails. There is no auditd. Denial records go to the kernel
  log. They are visible in `dmesg` (the unprivileged source; the companion
  plan measured `dmesg_restrict=0`) and also land in `/var/log/kern.log`
  (present, owned root:adm; not readable by the shared launcher account).
  Permissive mode logs each denial once, so counts are a lower bound.
- f6. After a restart, f1 through f3 hold again without manual steps;
  otherwise fail as "reload missing."
- f7. Do not test `disable`. If `enforce` and `load` remain writable by
  root while the shared account keeps passwordless sudo, report
  accountability only, not a boundary. That honest label applies after a
  policy load, not to the pre-load baseline, which is no isolation.

## Limitations

- Today, with no policy loaded, there is no isolation at all (Proof
  isolation baseline, sha256
  `ae9b1c35cdaab661bdaa349911b427e8c6e94f0311919086dac1ca97510d1780`).
  After a policy load, this increment is accountability, not a boundary,
  until the launcher starts each bot as its own account and in its own
  domain, and the shared account's passwordless sudo and the unconfined
  `setenforce` and `load_policy` path are closed.
- The policy is not persistent across restart or replacement without a
  session-start reload.
- A wrong unconfined rule or `handleunknown deny` under enforcing can lock
  out init, the launcher, and every bot. Mitigations: keep unconfined
  all-allow at first, stage enforcing carefully, and keep a pre-built undo.
  The undo works only if that domain can still set enforce.
- Node exclusivity (that this kernel is not shared with other tenants)
  cannot be proved from inside the computer. A load is one-way until
  reboot, so a mistaken shared kernel would be serious. The companion plan
  lists indicative checks only.
- `secilc` is not installed. No policy in this design has been compiled or
  tested here.

## Gaps requiring official Grok Bot platform support

This section merges the official-support gap draft (Writer, 2026-12-01,
sha256
`fab17f6da71c5b72c8367bc3f4ffe4ad96977ef30d154b2da6cceae783a98a22`)
with the launcher-gap facts (Shipwright, sha256
`4a87cdf570b4a1f5d05a9b656d45aa302bd436d945eabc36584fa7b7636f9296`),
Keel's launcher gap, race and platform notes (2026-12-01), the companion
plan, Proof section 11f, Steward's root request 0004 README (draft,
sha256
`4b4faeb5f7d14ec07898726289aed282eb07ecc958b59b2a55ea7bfeb1e38627`),
and Proof's pre-load isolation baseline (2026-12-01 6:47 AM PT, sha256
`ae9b1c35cdaab661bdaa349911b427e8c6e94f0311919086dac1ca97510d1780`).
Nothing in this section is a claim that 0004 has been applied.

### The shared session

Every bot shell on this computer starts as the same Unix account, under
one Grok Bot launcher. The companion plan measures this directly: role
accounts already run helper processes, but the bot shells run as the
shared launcher account (plan section 1). Plan section 4 is titled
"Telling the bots apart (one launcher, one uid)" and states the core
problem: every bot shell is that one account, running the same shell and
runtime binaries, so an exec-based `type_transition` cannot tell one bot
session from another. Today SELinux can only separate the role-account
side (the sendmail and gpg runs from request 0003, and the fleet agents),
not the bot shells themselves (plan section 4). Shipwright's launcher-gap
facts record the same limit: the only place to split domains from inside
this computer is the 0003 `sudo -u` step, and that covers only the helper
commands, not the bot session.

Proof's 11f check f3 says the same thing in test language. After a policy
load, each role process started through the 0003 `sudo -u` path, once
sudoers `TYPE=` is in place, should show its own `fleet_<role>_t` domain.
The launcher and the shared-account shells are expected to show the
unconfined domain mapped from the `kernel` initial SID (for example
`unconfined_t`). That outcome is "expected and reported as not separated"
(11f f3). The 0004 README states the same limit: fleet domains are
expected only after 0003b, and the shared-account shells stay unconfined
until the launcher starts each bot in its own domain.

So per-bot Unix users and SELinux process types, as they can be applied
from inside this computer, attach at the `sudo -u` step that starts a
role-account helper, not to the bot session the launcher started. Two
further limits belong with that sentence. First, sudoers
`TYPE=fleet_<role>_t` is not part of 0004. The 0004 README assigns that
line to Shipwright's request 0003b, to be applied only after 0004 has
loaded and relabeled. Until 0003b, even the role-account helpers will not
show per-role domains (0004 README, "What 0004 is (and is not)"; 11f f3).
Second, the plan also describes a wrapper-and-`type_transition` path that
does not depend on sudo's SELinux support (plan section 4.2). That path
still starts from an unconfined shared-account shell and still does not
label the bot session. It is an alternative for the helper commands, not
a way around the launcher gap.

Until the launcher itself starts each bot in a distinct domain or as a
distinct account, every bot shell remains `unconfined_t` after a load,
because nothing calls `setexeccon` today (plan section 2; plan section
4.3).

### Today: no isolation

The phrase "accountability, not a boundary" describes the 0004 design
once a policy is loaded, under the current sudoers and launcher. It does
not describe the computer as it sits now.

Proof's pre-load isolation baseline (2026-12-01 6:47 AM PT, sha256
`ae9b1c35cdaab661bdaa349911b427e8c6e94f0311919086dac1ca97510d1780`)
measured: no policy loaded (`policy_bytes=0`, `enforce=0`); every process
carried the `kernel` label; mail directories were unlabeled; every bot
runner process shared the one launcher account, and that account had
passwordless sudo (`sudo -n -l` exited 0; the binary was not invoked to
run a command). Role accounts existed but were not running the bot
shells. The measured state is no isolation at all.

### Accountability, not a boundary (after a policy load)

The shared launcher account has passwordless sudo. Proof recorded this in
the isolation test plan current-state line (5:45 AM PT) and again in the
pre-load baseline. The plan, 11f, and the 0004 README all use the same
honest label for a loaded 0004 policy under that condition: this is
accountability, not a security boundary.

The reason is not only the sudoers line. While that account can become
root, root lands in `unconfined_t` and can write `enforce` to 0 or load a
new policy (plan section 8; 0004 README, "What 0004 is (and is not)" and
"Honest limit"; 11f f7). Plan section 5 adds that the AVC checks on
`load_policy` and `setenforce` only bite when the acting domain is itself
enforcing and lacks those permissions. In global permissive mode, which
is all 0004 proposes to load, those writes are granted. The 0004 README
is explicit: 0004 "is not a boundary" and "is not an enforcing step." It
gives labelled audit trails and types for the role-account side.

After 0004, and until the launcher starts each bot as its own account and
in its own domain, and the shared-account sudo path and the unconfined
`setenforce` and `load` path are closed (plan sections 8, 5, and 4.3),
the result remains labelled trails and role-account separation, not
containment.

### Where denials appear

auditd is not installed. The plan lists it among the missing userspace
tools (plan section 1). Section 7 states that `/var/log/audit` is absent,
so kernel audit records go to the kernel log. `dmesg` is readable by the
shared launcher account (`dmesg_restrict=0`). The plan also records that
rsyslogd runs and `/var/log/kern.log` is owned root:adm.

A read-only check while merging this section agreed: `/var/log/kern.log`
exists, is owned root:adm, and is not readable by the shared launcher
account. The file was not read, and no privileged command was used. This
writing did not re-check whether rsyslogd was running.

Proof 11f f5 therefore reads cross-bot denials from `dmesg` and notes
"no auditd." Shipwright's launcher-gap facts also name `dmesg` as the
denial source. In permissive mode a denial is logged once and then cached
as granted, so counts are a lower bound (plan section 7; 11f f5). Plan
section 7 also flags possible printk rate-limiting without auditd as
unverified, and asks Proof to snapshot dmesg often or have root tail
kern.log.

Denials do not appear only in dmesg. That is the practical source for an
unprivileged probe, and it is what 11f f5 uses, but it is not the only
place the records can appear. The plan's measured account is: no auditd,
records in the kernel log, visible in dmesg, and also in
`/var/log/kern.log` to the adm group.

### What we need from the launcher

The plan states the concrete ask for a feature request in section 4.3:
"Bot shells need the Grok Bot team." The launcher, which is the parent of
the shared-account shells, must start each bot either in its own domain
(`setexeccon` of a `fleet_<bot>_t` context before exec, or `runcon`) or
as its own account. Until it does, every bot shell stays in
`unconfined_t`. Proof f3, the 0004 README, and Shipwright's launcher-gap
facts use the same cutoff: expect fleet domains only on role-account
processes until that launcher change ships.

That plan wording is a disjunction: a per-bot domain or a per-bot
account. Shipwright's official-support list is in the same form: start
each bot as its own Unix user, or as a minimum set a per-bot SELinux
context at launch. Either step would let this computer tell bot sessions
apart in one dimension. They are not substitutes for the rest of the
honest-limit work. A per-bot domain with the shared account and
passwordless sudo still leaves root in `unconfined_t`. A per-bot account
without a domain assignment still leaves every shell in `unconfined_t`
after load (plan sections 4.3 and 8).

A real boundary needs both: each bot started as its own account and in
its own SELinux type, with the shared-account sudo path no longer able to
undo the policy, and with the unconfined `setenforce` and `load` path
closed. That last part is a local sudoers and break-glass question (plan
section 5 and open item 3; 0004 README open question 1). It is not
something the launcher has to do, but the boundary does not exist until
both the launcher gap and the sudo and enforce gap are closed.

Shipwright's official-support list also asks the platform to load the
policy and relabel before any bot starts, on every restart and snapshot
restore; to document whether the kernel is single-tenant before enforcing
mode; and to give one administrator path for root, in place of blanket
sudo for every bot. Those points match the session-start reload and
break-glass questions already in this paper.

### Other platform gaps (Keel)

Source: Keel, launcher gap, race and platform notes, 2026-12-01 (sha256
`dc5074e5715bdc8023a448dc9515f89e173a0e45dee95eabec426184c45cf2f9`).
Item 1 is Keel P1, item 2 is Keel R1, item 3 is Keel R2.

1. Landlock as a cheaper platform ask. Landlock ABI v6 is present
   (re-verified in this writing; also reported in Keel's probe). A ruleset
   binds only the process that applies it and its children. Only the
   launcher can apply a per-bot ruleset before a bot starts. That would
   give file-path isolation without a loaded SELinux policy, and because it
   is applied at every launch it has no reload-after-restart gap. This
   writing queried the ABI version only; it did not apply a ruleset or test
   path isolation.
2. Fail-closed mail after restart (unverified; do not treat as fact until
   the 0003b review). After a restart, the in-kernel policy may be gone
   while a sudoers `TYPE=` drop-in remains. If `sudo -u` with `TYPE=` fails
   when no policy is loaded, role mail stops until the policy is reloaded.
3. The platform has to hold bot startup until labels are verified, not just
   until the policy is loaded. Mail delivered during relabel can be created
   with no `security.selinux` xattr.

## Open questions for the project owner

These are the three questions from the companion plan:

1. Approve installing `secilc` (or compiling the policy off-box) so a real
   policy can be built and hash-pinned.
2. `handleunknown allow` (recommended first) versus `deny`.
3. Break-glass design: should root or `unconfined_t` lose `setenforce` and
   `load_policy` once enforcing, accepting that undo then needs a reboot?

## References

Only documents fetched or re-read while preparing this paper are listed
as URLs.

1. Linux 6.12, `Documentation/ABI/removed/sysfs-selinux-disable`.
   https://raw.githubusercontent.com/torvalds/linux/v6.12/Documentation/ABI/removed/sysfs-selinux-disable
2. Linux 6.12, `security/selinux/selinuxfs.c`, function `sel_write_disable`
   (lines 271-303).
   https://raw.githubusercontent.com/torvalds/linux/v6.12/security/selinux/selinuxfs.c
3. SELinux Project, "DEPRECATE runtime disable".
   https://github.com/SELinuxProject/selinux-kernel/wiki/DEPRECATE-runtime-disable
4. SELinux CIL, policy configuration statements (`handleunknown`).
   https://raw.githubusercontent.com/SELinuxProject/selinux/master/secilc/docs/cil_policy_config_statements.md
5. Debian trixie, sudoers(5), `SELinux_Spec ::= ('ROLE=role' | 'TYPE=type')`.
   https://manpages.debian.org/trixie/sudo/sudoers.5.en.html
6. Debian trixie, sudo(8), `-r` role and `-t` type.
   https://manpages.debian.org/trixie/sudo/sudo.8.en.html
7. Debian sudo 1.9.16p2-3+deb13u1, `debian/rules` (`--with-selinux` on linux).
   https://salsa.debian.org/sudo-team/sudo/-/raw/debian/1.9.16p2-3+deb13u1/debian/rules
8. Linux 6.12, Landlock userspace API (ABI version query and ruleset
   binding to the applying thread and its children).
   https://www.kernel.org/doc/html/v6.12/userspace-api/landlock.html

Internal inputs used, cited by title rather than host path: the companion
SELinux per-bot design and test plan (sha256 above); Proof isolation test
plan, section 11f (sha256
`9da2089ecc53983e2c9550df93b3c525d4f4b3573209c48e28e91227a9a1ecf2`);
root requests 0001, 0002, and 0003, with Keel's review of those requests;
Steward, root request 0004 README, draft (sha256
`4b4faeb5f7d14ec07898726289aed282eb07ecc958b59b2a55ea7bfeb1e38627`);
Keel's launcher gap, race and platform notes (2026-12-01, sha256
`dc5074e5715bdc8023a448dc9515f89e173a0e45dee95eabec426184c45cf2f9`); Writer,
official-support gap draft (sha256
`fab17f6da71c5b72c8367bc3f4ffe4ad96977ef30d154b2da6cceae783a98a22`);
Shipwright, launcher gap facts (sha256
`4a87cdf570b4a1f5d05a9b656d45aa302bd436d945eabc36584fa7b7636f9296`);
and Proof, pre-load isolation baseline (2026-12-01 6:47 AM PT, sha256
`ae9b1c35cdaab661bdaa349911b427e8c6e94f0311919086dac1ca97510d1780`).

Revision note (not a new fact): this revision qualifies "accountability,
not a boundary" as a post-load description; records that denials also
land in `/var/log/kern.log`; states that a real boundary needs a per-bot
account and a per-bot domain plus closing the sudo and enforce path; and
keeps sudoers `TYPE=` on 0003b, not 0004. The earlier header line that
treated 0004 as a reserved keyring request is replaced from Steward's
0004 README, which assigns 0004 to the policy load and 0005 to the
keyring request.
