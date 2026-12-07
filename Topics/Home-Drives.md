Reference for how personal home drives work in the lab: one H: drive per user on the NAS, mapped by Group Policy. Builds on [File Share Access Concepts](File%20Share%20Access%20Concepts.md), which covers how a client finds and opens a share in the first place.

## The big idea

A home drive is a private folder for each user that only they (and admins) can open. Every user gets the same drive letter and the same path, `\\truenas.landon.lab\Home`, but each one lands in their own folder.

Think of it like a row of lockers in a hallway. Everyone walks down the same hallway, but each person's key only opens their own locker.

## How TrueNAS does it

- Dataset `labpool/Home` is the hallway.
- SMB share `Home` points at it, with the purpose set to **Private Datasets Share**.
- With that purpose, TrueNAS creates a child dataset for a user the first time they connect, and drops them straight into it. Nobody has to make 50 folders by hand.
- Because each user gets a real ZFS dataset (not just a folder), I can put quotas and snapshots on one user without touching anyone else.

### Naming schema

The share has a dataset naming schema that decides what the per-user dataset is called.

- `%U` = username
- `%D` = domain

The default in my setup was `%D/%U`, which made `Home/LANDON/hruser`. That extra LANDON layer is what broke access the first time (see permissions below). I changed it to `%U`, so now it's just `Home/hruser`. In a lab with one domain there's no reason for the domain level.

## Permissions on the parent

The parent `labpool/Home` ACL is set so users can walk through it but not look around in it:

| Who | Permission | Why |
|---|---|---|
| owner@ / group@ (root) | Full Control | Default, left alone |
| BUILTIN\Administrators | Full Control | Admins can get to everything |
| Domain Admins | Full Control | Same |
| Domain Users | Traverse | Can pass through to their own folder but can't list or open anyone else's |
| BUILTIN\Users | Removed | Too broad for a private share |

**Traverse** means "you can walk through this folder to get somewhere deeper, but you can't see what's in it." Like being allowed down the hallway without being able to open other lockers.

### The rule to remember

A user needs permission on **every folder in the path**, not just the last one. If any folder between the share root and their own folder blocks them, they get "You do not have permission" even when their own folder is wide open.

So the traverse entry for Domain Users should **inherit to directories**. Without inheritance, any new level that gets created (like the LANDON folder from `%D/%U`) won't have the traverse entry and the path dies there.

## Mapping H: with Group Policy

The H: drive is a Drive Map item in the existing **Map Department Share** GPO:

- Action: **Update**
- Location: `\\truenas.landon.lab\Home`
- Drive letter: H:

The GPO is linked to the **Corp/Users** OU, so the HR, IT, and Sales OUs under it inherit it. Security filtering is Authenticated Users.

Update vs Create vs Replace:
- **Create** only makes the drive if it doesn't exist.
- **Replace** deletes and recreates it every time.
- **Update** creates it if it's missing and fixes it if it's wrong. It's the usual safe pick.

## Two layers of access

This is the part that's easy to mix up when something doesn't show up:

1. **Group Policy decides who gets the drive letter.** GPO link, security filtering, and item-level targeting.
2. **The share and NTFS/ZFS ACLs decide what you can see once you're in.**

If the drive letter never appears, look at layer 1. If the drive appears but says access denied, look at layer 2.

**Item-level targeting** is a filter on a single Drive Map item, like "only map this if the user is in IT-Staff." It's useful, but it sits on top of everything else. If the GPO applies and one drive still doesn't map, check the targeting on that item.

## Department share vs home drive

| | Department share (Z:) | Home drive (H:) |
|---|---|---|
| Path | `\\truenas.landon.lab\DepartmentShare` | `\\truenas.landon.lab\Home` |
| Who sees what | Everyone in a department shares one folder (hr, it, sales) | Each user only sees their own |
| How access is granted | AGDLP: HR-Staff (global) -> FileShare-HR-RW (domain local) -> ACL | Per-user dataset owned by that user |
| Folders made by | Me, ahead of time | TrueNAS, on first connect |

One share with a folder per department is a normal corporate setup. The other common way is a separate share for each department. Either works, it mostly comes down to how you want to manage it.

## Troubleshooting checklist

- **Can't reach the share at all:** `Test-NetConnection truenas.landon.lab -Port 445`. If DNS works but 445 fails, check whether the SMB service is even running on the NAS before blaming the firewall.
- **Drive letter missing:** `gpresult /r` to see if the GPO applied, then check item-level targeting. `net use H: \\truenas.landon.lab\Home` by hand tells you if the share itself works.
- **"You do not have permission":** walk the path folder by folder and check the ACL at each level.
- **"The local device name is already in use":** an old remembered mapping is holding the letter. `net use` to list, `net use Z: /delete` to clear it.

Learned in:
- [2026-12-06 Home Drives and Share Troubleshooting](../Sessions/2026-12-06%20Home%20Drives%20and%20Share%20Troubleshooting.md)

See also:
- [File Share Access Concepts](File%20Share%20Access%20Concepts.md)
- [MikroTik-Firewall-Ruleset](MikroTik-Firewall-Ruleset.md)
- [AD-Ports-and-Services](AD-Ports-and-Services.md)
