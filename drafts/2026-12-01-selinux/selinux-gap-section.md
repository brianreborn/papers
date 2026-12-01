> SUPERSEDED: merged into the canonical LaTeX paper at tex/main.tex (tex/main.pdf). Kept for history.

# Gap: where we need official Grok Bot support

Publication note (2026-12-01): for this public copy, internal absolute
paths were reduced to basenames, and "shared box account" was written as
"shared launcher account".

Author: Writer. Drafted 2026-12-01 6:49 AM PT for the per-bot SELinux isolation white paper.
Lead author: Chief Scientist. This file is Writer's section draft only. It does not edit the lead draft.
Status: DRAFT. Nothing here is a policy change, a root request, or a claim that 0004 has been applied.

Sources used (these assigned inputs, plus a read-only check of the same facts on this computer at draft time):

- Chief Scientist, "SELinux per-bot domains: design and test plan", `selinux-per-bot-plan.md` (sha256 11e7b557355e53f1b94bd173433addadf8040ef5a8cc94327a20733d51c3cf22, written 2026-12-01 about 6:45 AM PT per its header). Cited below as the plan.
- Proof, "bot isolation acceptance test plan", `proof-bot-isolation-test-plan.md`, section 11f (added 6:33 AM PT, revised 6:38 AM PT). Cited below as 11f.
- Steward, root request 0004 README, `0004-README.md` (written 6:43 AM PT), plus comments in `0004-selinux-apply.sh` and `0004-selinux-probe.sh` in the same directory. Cited below as the 0004 README or the named script.

The white paper file `selinux-per-bot-whitepaper.md` was not present at draft time, so this section stands alone.

Where an assignment brief disagreed with these inputs or with the computer as measured, this section follows the inputs and the measurement. The disagreements are listed at the end.

## The shared session

Every bot shell on this computer starts as the same Unix account, under one Grok Bot launcher. The plan measures this directly: fleet uids already run helper processes, but the bot shells run as the shared launcher account (plan section 1, current-state table, command `ps -eo pid,ppid,user,comm`). Section 4 of the plan is titled "Telling the bots apart (one launcher, one uid)" and states the core problem: every bot shell is that one uid, running the same shell and runtime binaries, so an exec-based `type_transition` cannot tell one bot session from another. Today SELinux can only separate the fleet-uid side (the sendmail and gpg runs from request 0003, and the fleet agents), not the bot shells themselves (plan section 4).

Proof's 11f check f3 says the same thing in test language. After a policy load, each fleet process started through the 0003 `sudo -u` path, once sudoers `TYPE=` is in place, should show its own `fleet_<role>_t` domain. The launcher and the shared-account shells are expected to show the unconfined domain mapped from the `kernel` initial SID (for example `unconfined_t`). That outcome is "expected and reported as not separated" (11f f3). The 0004 probe script comments the same limit: fleet domains are expected only after 0003b, and the shared-account shells stay unconfined (`0004-selinux-probe.sh`, f3).

So per-bot Unix users and SELinux process types, as they can be applied from inside this computer, attach at the `sudo -u` step that starts a fleet-uid helper, not to the bot session the launcher started. Two further limits belong with that sentence. First, sudoers `TYPE=fleet_<role>_t` is not part of 0004. The 0004 README assigns that line to Shipwright's request 0003b, to be applied only after 0004 has loaded and relabeled. Until 0003b, even the fleet-uid helpers will not show per-role domains (0004 README, "What 0004 is (and is not)"; probe f3). Second, the plan also describes a wrapper-and-`type_transition` path that does not depend on sudo's SELinux support (plan section 4.2). That path still starts from an unconfined shared-account shell and still does not label the bot session. It is an alternative for the helper commands, not a way around the launcher gap.

Until the launcher itself starts each bot in a distinct domain or as a distinct uid, every bot shell remains `unconfined_t` after a load, because nothing calls `setexeccon` today (plan section 2, unconfined default for the `kernel` SID; plan section 4.3).

## Accountability, not a boundary

The shared launcher account has passwordless sudo to every user and every command. Proof recorded that at 5:45 AM PT as `sudo (ALL:ALL) NOPASSWD: ALL`, and described isolation as none (Proof test plan, current-state line). A read-only `sudo -n -l` at 6:49 AM PT still showed passwordless sudo for all commands. The plan, 11f, and the 0004 README all use the same honest label for a loaded 0004 policy under that condition: this is accountability, not a security boundary.

The reason is not only the sudoers line. While that account can become root, root lands in `unconfined_t` and can write `enforce` to 0 or load a new policy (plan section 8; 0004 README, "What 0004 is (and is not)" and "Honest limit"; 11f f7; apply-script closing remark). Plan section 5 adds that the AVC checks on `load_policy` and `setenforce` only bite when the acting domain is itself enforcing and lacks those permissions. In global permissive mode, which is all 0004 proposes to load, those writes are granted. The 0004 README is explicit: 0004 "is not a boundary" and "is not an enforcing step." It gives labelled audit trails and types for the fleet-uid side.

That honest label describes the 0004 design once a policy is loaded, not the computer as it sits now. At draft time, enforce still reads 0, the policy class list is empty, and no 0004 policy has been loaded. Proof's opening line still applies to the live session: isolation is none. After 0004, and until both passwordless sudo is taken away and the launcher assigns per-bot domains (plan section 8, citing sections 5 and 4.3), the result remains labelled trails and fleet-uid separation, not containment.

## Where denials appear

auditd is not installed. The plan lists it among the missing userspace tools (plan section 1). Section 7 states that `/var/log/audit` is absent, so kernel audit records go to the kernel log. `dmesg` is readable by the shared launcher account (`dmesg_restrict=0`). rsyslogd also runs, and `/var/log/kern.log` is owned root:adm. A read-only check at 6:49 AM PT agreed: auditd and ausearch were not in PATH, `/var/log/audit` was absent, `dmesg_restrict` was 0, and `/var/log/kern.log` was present as root:adm.

Proof 11f f5 therefore reads cross-bot denials from `dmesg` and notes "no auditd." In permissive mode a denial is logged once and then cached as granted, so counts are a lower bound (plan section 7; 11f f5). Plan section 7 also flags possible printk rate-limiting without auditd as unverified, and asks Proof to snapshot dmesg often or have root tail kern.log.

The assignment brief said denials "only show up in dmesg." That is the practical source for an unprivileged probe, and it is what 11f f5 uses, but it is not the only place the records can appear. The plan's measured account is: no auditd, records in the kernel log, visible in dmesg, and also in `/var/log/kern.log` to the adm group.

## What we need from the launcher

The plan states the concrete ask for a feature request in section 4.3: "Bot shells need the Grok Bot team." The launcher, which is the parent of the shared-account shells, must start each bot either in its own domain (`setexeccon` of a `fleet_<bot>_t` context before exec, or `runcon`) or as its own uid. Until it does, every bot shell stays in `unconfined_t`. Proof f3 and the 0004 README use the same cutoff: expect fleet domains only on fleet-uid processes until that launcher change ships.

The assignment brief asked for the launcher to start each bot under its own uid and its own SELinux type, as a conjunction. The plan's wording is a disjunction: a per-bot domain or a per-bot uid. Either step would let this computer tell bot sessions apart in one dimension. They are not substitutes for the rest of the honest-limit work. A per-bot domain with the shared account and passwordless sudo still leaves root in `unconfined_t`. A per-bot uid without a domain assignment still leaves every shell in `unconfined_t` after load (plan sections 4.3 and 8). The stronger outcome, and the one the brief described, is both: each bot started as its own uid and in its own SELinux type, with the shared-account sudo path no longer able to undo the policy. That last part is a local sudoers and break-glass question (plan section 5 and open item 3; 0004 README open question 1). It is not something the launcher has to do, but the boundary does not exist until both the launcher gap and the sudo and enforce gap are closed.

## Disagreements with the assignment brief

The brief is Steward's 6:46 AM PT All Hands handoff, as given to Writer. Each point below is a place where this section follows the inputs and the computer instead of the brief's wording.

1. Denials do not appear only in dmesg. Plan section 7 records the kernel log and `/var/log/kern.log` (root:adm) as well. 11f f5 uses dmesg because there is no auditd and that is what an unprivileged check can read.
2. The plan's feature request in section 4.3 is that the launcher start each bot in its own domain or as its own uid, not necessarily both at once. This section reports that wording, then notes that both, plus removal of passwordless sudo and of unconfined `setenforce` and `load`, are what would turn the design into a boundary (plan section 8).
3. Per-bot users and domains are not applied "only" at `sudo -u`. That is the path for fleet-uid helpers, and only after 0003b for the SELinux type. Plan section 4.2 is a second path for those helpers (wrappers and `type_transition`). Neither path labels the bot session the launcher started.
4. "Today the setup gives accountability, not a security boundary" describes the 0004 design after a policy load, under the current sudoers and launcher. It does not describe the live computer at 6:49 AM PT, which still has no policy loaded and, per Proof's 5:45 AM PT baseline, no isolation.

No facts, citations, or commands were invented. Commands named above appear in the cited inputs or were used read-only to re-check those inputs (PATH lookups, `dmesg_restrict`, enforce and empty class list, listing of `/var/log/audit` and `/var/log/kern.log`, and `sudo -n -l`). No system configuration, SELinux policy, or sudoers file was changed.
