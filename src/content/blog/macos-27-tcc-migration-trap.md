---
title: 'The migration trap: moving privacy permissions from configuration profiles to Blueprints on macOS 27'
description: 'Moving privacy grants from a TCC profile to a Jamf Blueprint on macOS 27 leaves apps without access or a prompt. How to spot it and fix it.'
pubDate: 2026-12-31
tags: ['macos', 'jamf', 'tcc', 'privacy']
---

As Jamf pushes Mac admins to move configuration profiles to Blueprints, a
common way is to deploy the Blueprint first and remove the profile afterwards,
to keep the apps' permissions the same across the Mac fleet. However, every Mac
that had the old grant then loses it, and the app cannot even ask for it again.
Nothing breaks in a dangerous way, but the fleet no longer follows what Jamf
says it should, and that is a gap we do not want.

This post explains why it happens on macOS 27, how to spot it, and how to fix
it with one `tccutil` command per app. Along the way it covers what Apple
changed in 27.3 for anyone who reads TCC from a script.

I tested on a managed test Mac on macOS 27.3, my own managed Mac on macOS
27.3.1, and a Mac on macOS 26.6.2 for comparison.

## Why you are migrating at all

Apple deprecated 5 keys of the TCC profile payload,
`com.apple.TCC.configuration-profile-policy`, in macOS 27.0. Apple's
[device-management repo](https://github.com/apple/device-management) marks
them in Release-v27.3, and none has been removed yet:

| TCC profile key | Nearest declaration permission | What I saw |
| --- | --- | --- |
| `Services.Accessibility` | `Accessibility` | works as a recommendation, and moving to it is the trap |
| `Services.BluetoothAlways` | `Bluetooth` | not tested |
| `Services.Camera` | `Camera` | not tested |
| `Services.Microphone` | `Microphone` | not tested |
| `Services.SpeechRecognition` | none. The closest is `Dictation` | `Dictation` created no row, and did not restore speech recognition |

Apple's release notes point to the `Privacy` key of the
`com.apple.configuration.app.settings` declaration for Accessibility,
BluetoothAlways and SpeechRecognition, and say nothing for Camera and
Microphone. SpeechRecognition has nowhere to go yet, so if you rely on that
grant, keep the old key until Apple adds a permission for it.

The declaration does not do what the profile did. Apple's deployment guide,
[Manage privacy consent on Apple devices](https://support.apple.com/guide/deployment/dep1b0132508/web),
published 3 November 2026, describes it: on supervised Macs on macOS 27, the
declaration supplies default permissions, the user sees one prompt with Allow
as the default button, and the user can click Not Now or change the choice
later in System Settings. So a profile grant is silent, and a declaration grant
is a recommendation that the user answers.

That difference is fine on its own. The trap is in the move between them.

## How the usual migration walks into it

To keep every app working through the move, you overlap the two:

1. Add the permission to a Blueprint, as a declaration, while the old
   configuration profile still grants it.
2. Check that the Blueprint has reached the Macs.
3. Remove the old profile, or its TCC payload.

After step 3, the app has no access, and no prompt appears when it asks. The
user cannot fix it, and System Settings shows nothing to switch on.

Here is the record behind it. On macOS 27, a TCC profile's Accessibility grant
writes a row to a new table in the TCC database, `managed_overrides`, with
`auth_value` 2 (allowed). When the profile goes, that row stays, drops to
`auth_value` 1 (not decided), and keeps a set of `flags` that stops the
declaration from ever prompting. I reproduced it on a test Mac:

| Step | iTerm's row in `managed_overrides` | `tccutil list` | Prompt when iTerm asks |
| --- | --- | --- | --- |
| granted by the TCC profile | `auth_value` 2, `flags` 352 | `granted` | n/a |
| profile key removed, declaration in place | `auth_value` 1, `flags` 480 | `denied` | none |
| after `sudo tccutil reset Accessibility com.googlecode.iterm2` | `auth_value` 1, `flags` 0 | `denied` until the user answers | yes, on iTerm's next start |

That was the switch in one step: the profile key removed and the declaration
added in the same change. The overlap ends the same way. I tested it on the
same Mac with Ghostty, which had no TCC record to start with:

| Step | Ghostty's row in `managed_overrides` | `tccutil list` |
| --- | --- | --- |
| a TCC profile grants Accessibility | `auth_value` 2, `flags` 352 | `granted` |
| a Blueprint adds the declaration, and the profile stays | unchanged | `granted` |
| the profile is removed | `auth_value` 1, `flags` 480 | `denied` |

While both are in place, nothing changes, so the overlap looks safe. The moment
the profile goes, the row falls into the trap. The overlap protects nothing.

## Why it is a gap, not a hazard

The trap fails closed. Nobody gets access they should not have: the app simply
loses a permission it used to have. So it is not a security hole.

It is a gap in control. Jamf says the app should have the permission, or at
least be offered it, and the Mac does neither. Until someone resets the record,
the fleet does not follow what Jamf mandates. Features that need the permission
stop working, such as a terminal's system-wide hotkey, and users usually raise a
ticket rather than find the cause.

## How to spot it

`tccutil list` can now answer for one app, with no root:

```sh
tccutil list -s Accessibility -b com.googlecode.iterm2; echo "exit $?"
```

It prints `granted`, `denied` or `limited`, and exits 0, 1 or 2. In the trap it
says `denied`. But it says the same for an app that was never asked and one the
user turned down, so it tells you something is wrong, without the real reason.

The reason is in `managed_overrides`. This needs root, from a Terminal with Full
Disk Access:

```sh
sudo /usr/bin/sqlite3 -header -column "/Library/Application Support/com.apple.TCC/TCC.db" "SELECT client, auth_value, admin_auth_value, flags FROM managed_overrides WHERE service='kTCCServiceAccessibility';"
```

A row at `admin_auth_value` 2 and `auth_value` 1 means the MDM recommends the
permission and the user has not allowed it. Then `flags` says whether the app
can still be asked. These are the values I saw:

| `auth_value` | `admin_auth_value` | `flags` | What had happened | Prompts when the app asks |
| --- | --- | --- | --- | --- |
| 1 | 2 | 0 | recommended, never asked, or just reset | yes |
| 2 | 2 | 32 | the user clicked Allow | n/a |
| 2 | 2 | 352 | granted by a TCC profile key | n/a |
| 1 | 2 | 128 | stale: the MDM stopped recommending it | no |
| 2 | 2 | 160 | stale, and the user had allowed it | n/a |
| 1 | 2 | 480 | the migration trap | no |

Every row that could not prompt had the 128 bit set in `flags`. That is my
reading of a handful of rows on real Macs, not anything Apple documents.

## How to fix it

Reset the permission for each affected app, once, after the old profile is
gone:

```sh
sudo tccutil reset Accessibility com.googlecode.iterm2
```

The row drops to `flags` 0, and the app's next request shows the prompt. The
user clicks Allow, and the row reads `auth_value` 2.

To do it across a fleet, a script can find the rows to reset itself:

- `admin_auth_value` 2: the MDM recommends it
- `auth_value` not 2: the user has not allowed it
- and not `auth_value` 1 with `flags` 0: a reset cannot improve that state, and
  resetting it again on every run would only ask the user again

Run it once per Mac after the profile is removed, and keep it in Self Service
for anyone who clicks Not Now. Tell users first: each affected app will ask
once, with your organisation's name in the prompt.

## The reverse: withdrawing a grant

The same table bites when you remove a permission. Removing the declaration
does not remove the row, so a user who allowed the app keeps the access, and a
stale row that was never allowed can never prompt again. What worked, in this
order:

1. `tccutil reset` for the permission and the app. That revokes the user's
   Allow, and leaves the row at `auth_value` 1.
2. Deliver the permission as `None` in the declaration. macOS then deletes the
   row.
3. Remove the entry.

Order matters. `None` left an allowed row alone, and deleted it only after a
reset and a second delivery. A stale row that was never allowed went straight
away with `None`.

## Background: what changed for scripts in 27.3

| | macOS 26.6.2 | macOS 27.3 |
| --- | --- | --- |
| `tccutil` commands | `reset` | `reset` and `list` |
| TCC.db schema version | 32 | 37 |
| TCC.db tables | `access`, `access_overrides`, `active_policy`, `admin`, `expired`, `integrity_flag`, `policies` | the same, plus `managed_overrides` |
| MDM privacy permissions | TCC profile only | TCC profile, or the declaration |

`tccutil list` is new, and its manual page has not caught up: it is still dated
2012, and still says "One command is currently supported". It runs as a normal
user, and it reports both kinds of MDM grant.

`managed_overrides` has the columns of the `access` table, minus the process
and reminder columns, plus `admin_auth_value`. Two columns carry the decision,
and Apple documents neither:

- `auth_value` is the decision tccd acts on. The community decoding, from
  [Rainforest QA's deep dive](https://www.rainforestqa.com/blog/macos-tcc-db-deep-dive),
  is 0 denied, 1 unknown, 2 allowed, 3 limited
- `admin_auth_value` holds what the MDM asked for. The only value I saw was 2,
  the recommendation to allow. A `None` in the declaration does not write a 0:
  it deletes the row, unless the user had allowed it

Others found the table before me, and their notes are worth reading:

- a report on [Apple's developer forums](https://developer.apple.com/forums/thread/858535)
  saw it on 27.0.1, with a row that stays after unenrolment at `flags` 480, and
  an Apple engineer confirmed a related bug
- the [MacPerms research notes](https://github.com/BookCatKid/MacPerms) read
  `admin_auth_value` as the admin's verdict and `auth_value` as the user's
- [MurtenUtilities](https://github.com/L-K-M/MurtenUtilities/pull/58) merges the
  table into its permission checker
- [ipsw-diffs](https://github.com/blacktop/ipsw-diffs) shows the table's SQL in
  the strings of the tccd binary during the 27.0 betas

None of them covers the migration trap, what the `flags` values mean, or the
order for withdrawing a grant, as far as I could find on 31 December 2026.

## Which source to trust

No single table holds the answer. tccd decides from the `access` table,
`managed_overrides`, the TCC profile grants in `MDMOverrides.plist`, and
whether the app's code signature matches. So I ask in this order:

1. Is the app allowed? `tccutil list -s SERVICE -b BUNDLE_ID`. It matched
   System Settings and what the app could do, once a change had settled.
2. Why, or why not? `managed_overrides` for anything an MDM set, `access` for
   user and system decisions, `MDMOverrides.plist` for TCC profile grants.
3. What does the app itself see? Use the app's own feature that needs the
   permission. A check run in Terminal tests Terminal.


## A read-only report script

This script puts it together. As your user, it uses `tccutil list` only. As
root, from a Terminal with Full Disk Access, it also reads the schema version,
`access` and `managed_overrides`, with a `state` column that marks trapped rows
as "cannot prompt". It works in the `/bin/bash` 3.2 that ships with macOS, and
it never writes to the database.

```bash
#!/bin/bash
#
# tcc-report.sh - a read-only report of TCC privacy decisions on macOS 27.3.
#
# Usage:
#   ./tcc-report.sh [SERVICE]          as your user: tccutil only
#   sudo ./tcc-report.sh [SERVICE]     as root: tccutil and TCC.db
#
# SERVICE is a TCC service name without the kTCCService prefix, such as
# Accessibility. The default is Accessibility. Run "tccutil list" for the names.
#
# Reading TCC.db needs Full Disk Access for the process that runs this, even
# as root. Give it to Terminal for the test, and take it away afterwards.
# The script changes nothing: it never writes to TCC.db and never resets.

set -uo pipefail
export PATH="/usr/bin:/bin:/usr/sbin:/sbin"

readonly db="/Library/Application Support/com.apple.TCC/TCC.db"
readonly service="${1:-Accessibility}"

# The service name goes into a sqlite3 query, so allow letters only.
if [[ ! "${service}" =~ ^[A-Za-z]+$ ]]; then
    echo "error: '${service}' is not a TCC service name" >&2
    exit 2
fi

echo "macOS $(sw_vers -productVersion) ($(sw_vers -buildVersion)), service ${service}"
echo

#######################################
# Part 1: tccutil list. Supported, and needs no root, from macOS 27.3.
#######################################

if ! tccutil list > /dev/null 2>&1; then
    echo "tccutil list: not on this macOS. It arrived in 27.3."
else
    echo "tccutil list -s ${service}: apps with a decision"
    found=0
    while IFS= read -r client; do
        [[ -z "${client}" ]] && continue
        found=1
        tccutil list -s "${service}" -b "${client}" > /dev/null 2>&1
        case $? in
            0) state="granted" ;;
            1) state="denied" ;;
            2) state="limited" ;;
            *) state="unknown" ;;
        esac
        printf '  %-45s %s\n' "${client}" "${state}"
    done < <(tccutil list -s "${service}" 2> /dev/null)
    [[ ${found} -eq 0 ]] && echo "  none"
fi
echo

#######################################
# Part 2: TCC.db. Undocumented, and needs root with Full Disk Access.
#######################################

if [[ ${EUID} -ne 0 ]]; then
    echo "TCC.db: skipped. Run with sudo, from a Terminal with Full Disk Access."
    exit 0
fi

if ! version=$(sqlite3 "${db}" "SELECT value FROM admin WHERE key='version';" 2>&1); then
    echo "TCC.db: cannot read it (${version}). Give Terminal Full Disk Access."
    exit 1
fi
echo "TCC.db schema version ${version}"
echo

# Names for the codes, as the community has decoded them. Apple does not
# document them.
readonly labels="
    CASE auth_value WHEN 0 THEN 'denied' WHEN 1 THEN 'unknown'
                    WHEN 2 THEN 'allowed' WHEN 3 THEN 'limited'
                    ELSE auth_value END AS auth_value,
    CASE auth_reason WHEN 2 THEN 'user consent' WHEN 3 THEN 'user set'
                     WHEN 4 THEN 'system set' WHEN 5 THEN 'service policy'
                     WHEN 6 THEN 'MDM policy' WHEN 7 THEN 'override policy'
                     ELSE auth_reason END AS auth_reason"

echo "access: decisions, service ${service}"
sqlite3 -header -column "${db}" \
    "SELECT client, ${labels}, flags,
            datetime(last_modified, 'unixepoch') AS modified
     FROM access WHERE service = 'kTCCService${service}' ORDER BY client;"
echo

has_managed=$(sqlite3 "${db}" \
    "SELECT COUNT(*) FROM sqlite_master WHERE type='table' AND name='managed_overrides';")
if [[ "${has_managed}" != "1" ]]; then
    echo "managed_overrides: no such table. It arrived in macOS 27."
    exit 0
fi

# The state column is my reading of rows seen on macOS 27.3, not Apple's.
# A row with the 128 bit in flags never prompted, and a reset clears it.
echo "managed_overrides: what management set, and the user's answer, service ${service}"
sqlite3 -header -column "${db}" \
    "SELECT client, ${labels},
            CASE admin_auth_value WHEN 0 THEN 'deny' WHEN 2 THEN 'allow'
                 ELSE admin_auth_value END AS recommended,
            flags,
            CASE WHEN auth_value = 2 THEN 'allowed'
                 WHEN auth_value = 1 AND flags = 0 THEN 'can prompt'
                 WHEN (flags & 128) = 128 THEN 'cannot prompt'
                 ELSE 'declined or unknown' END AS state,
            datetime(last_modified, 'unixepoch') AS modified
     FROM managed_overrides WHERE service = 'kTCCService${service}' ORDER BY client;"

exit 0
```

On 26, part 1 says `tccutil list` is not there, and part 2 says there is no
`managed_overrides` table.

## What I still do not know

- what each `flags` bit means on its own, beyond 128
- whether the same trap happens for Bluetooth, Camera and Microphone

## Help me check this

If you manage Macs on 27, this query shows your rows without the binary
columns:

```sh
sudo /usr/bin/sqlite3 -header -column "/Library/Application Support/com.apple.TCC/TCC.db" "SELECT service, client, client_type, auth_value, auth_reason, admin_auth_value, flags, one_time_reprompt_eligible FROM managed_overrides;"
```

I would like to hear about any `flags` value not in the table above, the macOS
build it came from, and what had happened to that app: migrated, allowed,
declined, removed or unenrolled. Remove anything that identifies your organisation or your users first. Ideas,
opinions and thoughts are all welcome.

## Further reading

- [Manage privacy consent on Apple devices](https://support.apple.com/guide/deployment/dep1b0132508/web),
  Apple's deployment guide
- Howard Oakley's posts at The Eclectic Light Company, for TCC from the user's
  side:
  [Privacy: what TCC does and doesn't](https://eclecticlight.co/2023/02/10/privacy-what-tcc-does-and-doesnt/),
  [Should you reset its database or delete it?](https://eclecticlight.co/2023/02/09/should-you-reset-its-database-or-delete-it-the-woes-of-tcc/)
  and
  [How macOS Golden Gate 27.3 has changed privacy settings](https://eclecticlight.co/2026/12/16/how-macos-golden-gate-27-3-has-changed-privacy-settings/)
- [macOS 27: Accessibility granted via MDM ... leaves a stray TCC managed_overrides row after unenrollment](https://developer.apple.com/forums/thread/858535),
  on Apple's developer forums
- [MacPerms research notes](https://github.com/BookCatKid/MacPerms)
- [MurtenUtilities pull request 58](https://github.com/L-K-M/MurtenUtilities/pull/58)
- [ipsw-diffs](https://github.com/blacktop/ipsw-diffs), for the tccd strings
- [A deep dive into macOS TCC.db](https://www.rainforestqa.com/blog/macos-tcc-db-deep-dive),
  for the meaning of `auth_value` and `auth_reason`
