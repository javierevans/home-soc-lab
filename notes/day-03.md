# Day 3 · Users, permissions, and installing software

## What I did
- Learned how to read permission strings and what order they go in:
  type, then owner, group, others
- Learned how to change permissions with chmod
- Created a new user (alice) and tested permissions from her side
- Installed packages with apt (tree and htop)

## What I learned
- 755 = rwx r-x r-x
  - owner: read, write, execute (4+2+1 = 7)
  - group: read, no write, execute (4+0+1 = 5)
  - others: read, no write, execute (4+0+1 = 5)
- 644 = rw- r-- r--
  - owner: read, write, no execute (6)
  - group: read only (4)
  - others: read only (4)
- 600 = rw- --- ---
  - owner: read, write, no execute (6)
  - group: nothing (0)
  - others: nothing (0)
- /etc/shadow isn't readable by everyone because it holds the password hashes.
  Only the root user and the shadow group can read it. Others can't, so nobody
  can copy the hashes and try to crack them.
- A folder works like a building and a file like something inside it. alice
  couldn't read my file because she couldn't get into my home folder (the
  building), even when the file itself was open. /tmp is like the hallway:
  everyone can get in, so if I put the file there and open it up, she can read it.

## What confused me
- The "1 root root" and "1 root shadow" part of ls -l. Now I know:
  - 1 = link count (how many names point to the file)
  - first word = owner, second word = group
  - /etc/passwd → owner root, group root
  - /etc/shadow → owner root, group shadow
- That alice couldn't read the file even after chmod 644. The home folder was
  the reason, not the file.