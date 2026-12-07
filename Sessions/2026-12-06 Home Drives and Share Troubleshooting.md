## Home drives and share troubleshooting (2026-12-06)

## Goal

Test the department share after the firewall rewrite, then finally build personal home drives (H:) for every user. Home drives have been sitting in "What's next" for a while.

## Z: wouldn't open after the firewall rewrite

First thing after the new firewall went in, I logged into CLIENT01 and Z: (`\\truenas.landon.lab\DepartmentShare`) wouldn't open. Obvious suspect was the firewall since I'd just rewritten it.

DNS was fine, the name resolved to 10.10.30.100. So I checked the port:

```
Test-NetConnection 10.10.30.100 -Port 445
```

Failed. Lets think... if the firewall was blocking VLAN 20 -> 30, then something that isn't filtered should still get through. My laptop on VLAN 99 is allowed to reach everything, so I tried the same test from there. It also failed.

That pretty much cleared the firewall. If management can't reach 445 either, the problem is on the NAS.

It was. The **SMB service wasn't running** on TrueNAS. The NAS is the physical UGREEN box, so it came up on its own while DC01 was still down. TrueNAS checks AD when it starts, that check failed, and SMB never came up. Started the service and Z: opened right away.

> **Note to remember:** if DNS works and 445 doesn't, check if the service is even listening before touching the firewall. Testing from a second VLAN that's allowed everywhere is a quick way to rule the firewall in or out.

Made sure **Start Automatically** is ticked on SMB. Still something to watch since the NAS doesn't wait for DC01 like the VMs do with autostart order.

## Talking through the department share design

Before building home drives I wanted to make sure the department share was set up the normal way. It's one share with a dataset per department under `labpool/departmentshare` (hr, it, sales). Each department gets in through AGDLP:

```
HR-Staff (global) -> FileShare-HR-RW (domain local) -> ACL on the hr dataset
```

So users only see their own department's folder. That's a common corporate setup. The other way would be one share per department, which also works but means more shares and more drive maps to manage.

## Building the home drives

**TrueNAS**
- Made a new dataset `labpool/Home`
- Made an SMB share `Home` with the purpose **Private Datasets Share**

With that purpose TrueNAS makes a dataset for each user the first time they connect. Since they're real datasets I can do per-user quotas and snapshots later if I want.

**Parent ACL on labpool/Home**
- Kept owner@ / group@ (root), BUILTIN\Administrators, and Domain Admins at Full Control
- Domain Users set to **Traverse**
- Removed BUILTIN\Users

Traverse lets a user walk through the Home folder to get to their own, without being able to see or open anyone else's.

**Group Policy**

Added a second Drive Map to the existing **Map Department Share** GPO:
- Action: Update
- Location: `\\truenas.landon.lab\Home`
- Drive letter: H:

That GPO is linked to Corp/Users, so the HR, IT, and Sales OUs all inherit it. Security filtering is Authenticated Users.

## H: said "You do not have permission"

Logged in as hruser and H: showed up but wouldn't open. Looked at what TrueNAS made and it was:

```
Home/LANDON/hruser
```

Not `Home/hruser` like I expected. The default dataset naming schema is `%D/%U`, so it puts a domain folder first and the user under that.

Lets think about the path... to get to hruser's folder you have to go through Home, then LANDON, then hruser. My traverse entry for Domain Users was on Home, but the LANDON level didn't get it because it wasn't inheriting. So hruser got stopped at LANDON, even though their own folder was fine.

Fix:
1. Changed the naming schema to `%U`
2. Deleted the LANDON and hruser datasets
3. Reconnected as hruser

Now it made `Home/hruser` and H: opened.

> **Note to remember:** a user needs permission on every folder in the path, not just the one at the end. Give Domain Users Traverse on the parent and make it inherit to directories, so any new level in between gets it too.

## Then Z: didn't map

Fixed H: and now Z: wasn't showing up for hruser. Checked the obvious stuff first:

- `gpresult /r` showed the GPO applying from DC01.landon.lab, so the GPO itself was fine
- `net use Z: \\truenas.landon.lab\DepartmentShare` by hand worked, so the share and permissions were fine

So the GPO applies, the share works, but the drive doesn't map. That narrows it down to the Drive Map item itself. Opened it up and the Z: item had **item-level targeting** set to "user is a member of LANDON\IT-Staff". hruser is in HR, so it got skipped every time.

Unticked item-level targeting, ran `gpupdate /force`, logged off and back on. Both Z: and H: showed up.

Earlier in the night I also got "The local device name is already in use" when mapping Z: by hand. That was just an old remembered Z: mapping holding the letter. `net use Z: /delete` clears it.

> **Note to remember:** there are two layers here. Group Policy (link, security filtering, item-level targeting) decides who gets the drive letter. The share and file ACLs decide what you can see once you're in. Drive missing = look at GPO. Drive there but access denied = look at permissions.

## What I learned

- A service being down looks a lot like a firewall block. Test from somewhere that isn't filtered to tell the difference.
- The physical NAS doesn't follow my ESXi autostart order, so it can come up before DC01.
- Private Datasets Share does the per-user folder work for me, but the naming schema matters.
- Permissions have to work on every folder in the path.
- GPO decides who gets the drive, ACLs decide what's inside.

## Follow-ups
- [ ] Confirm Domain Users Traverse on `labpool/Home` inherits to directories
- [ ] Try a quota on one user's home dataset
- [ ] Think about how to keep TrueNAS SMB from coming up before DC01 after a power loss

### See also
- [Home-Drives](../Topics/Home-Drives.md)
- [File Share Access Concepts](../Topics/File%20Share%20Access%20Concepts.md)
- [MikroTik-Firewall-Ruleset](../Topics/MikroTik-Firewall-Ruleset.md)
- [2026-11-08 Default-Deny Firewall and Share Flow](2026-11-08%20Default-Deny%20Firewall%20and%20Share%20Flow.md)
