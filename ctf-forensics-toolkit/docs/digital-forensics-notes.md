# Digital Forensics — Advanced Notes: Step-by-Step Commands

A practical, sequential reference for both **CTF forensics** and **real-case investigation**: for any given problem, which step and which command to run.

> ⚠️ Use only on evidence/CTF challenges you own or are explicitly authorized to analyze.

---

## 1. Core Workflow (always in this order)

1. **Identify** — What evidence exists? (disk image, RAM dump, pcap, log, mobile backup, file)
2. **Preserve** — Keep the original copy untouched; take a hash; work only on a copy.
3. **Acquire** — Take the image/dump in a read-only manner.
4. **Analyze** — File system, memory, network, logs, artifacts.
5. **Timeline** — Arrange all events in chronological order.
6. **Report** — Document what you found, how you found it, which commands you used, with hashes.

### First 5 commands for any CTF file

```bash
file target
exiftool target
strings -n 6 target | grep -iE "flag|ctf|\{"
binwalk target
xxd target | head
```

---

## 2. Tool Setup (Kali / SIFT)

```bash
sudo apt update
sudo apt install -y sleuthkit autopsy foremost scalpel testdisk bulk-extractor \
  binwalk exiftool volatility3 wireshark tshark zeek ewf-tools libewf-dev \
  dc3dd dcfldd regripper libpff-dev pff-tools chntpw yara hashdeep \
  ffmpeg sqlite3 python3-pip git

pip install plaso volatility3 oletools evtx pefile yara-python --break-system-packages

mkdir -p ~/case01/{evidence,work,output,notes}
```

Additional tools (from GitHub): Eric Zimmerman tools (Windows, via Wine/VM), Chainsaw, Hayabusa, KAPE, Velociraptor, CyberChef.

---

## 3. Evidence Collection & Integrity

**Step 1 — Identify the device**

```bash
lsblk -f
sudo fdisk -l
```

**Step 2 — Write-block (concept)**: use a hardware write blocker; if unavailable, mount read-only.

```bash
sudo blockdev --setro /dev/sdb
```

**Step 3 — Take the image**

```bash
sudo dc3dd if=/dev/sdb of=~/case01/evidence/disk.dd hash=sha256 \
  log=~/case01/notes/acq.log

# Or E01 format
sudo ewfacquire /dev/sdb -t ~/case01/evidence/disk -c best

# For a damaged disk
sudo ddrescue /dev/sdb disk.dd rescue.map
```

**Step 4 — Verify hash**

```bash
sha256sum disk.dd > disk.dd.sha256
sha256sum -c disk.dd.sha256
md5sum disk.dd
hashdeep -c sha256 -r evidence/ > hashes.txt
```

**Step 5 — Make a working copy**, and set the original to `chmod 444`.

**Mounting an E01:**

```bash
mkdir /mnt/ewf /mnt/disk
sudo ewfmount disk.E01 /mnt/ewf
sudo mount -o ro,loop,show_sys_files,streams_interface=windows /mnt/ewf/ewf1 /mnt/disk
```

---

## 4. Disk Image Analysis (Sleuth Kit)

**Step 1 — View partitions**

```bash
mmls disk.dd
```
Note the **Start** sector from the output (commonly `2048`).

**Step 2 — File system information**

```bash
fsstat -o 2048 disk.dd
```

**Step 3 — List files (including deleted)**

```bash
fls -r -o 2048 disk.dd | head -50
fls -r -d -o 2048 disk.dd          # deleted only
fls -r -p -o 2048 disk.dd | grep -i "flag\|secret\|password"
```

**Step 4 — Extract files**

```bash
istat -o 2048 disk.dd 1234          # inode info, MACB timestamps
icat -o 2048 disk.dd 1234 > recovered.bin
tsk_recover -o 2048 -e disk.dd out/  # recover all files
```

**Step 5 — Unallocated space & slack**

```bash
blkls -o 2048 disk.dd > unalloc.bin
blkls -s -o 2048 disk.dd > slack.bin
strings -a unalloc.bin | grep -i flag
```

**Step 6 — Mount for viewing (read-only)**

```bash
sudo mount -o ro,loop,offset=$((2048*512)) disk.dd /mnt/disk
```

GUI: run `autopsy`, open a new case, add the image, and use the Keyword Search, Timeline, Deleted Files, and Web History modules.

**What to look for:** suspicious filename/extension mismatches, hidden files, ADS (NTFS Alternate Data Streams — marked with `:` in `fls`), unusual timestamps (MACB).

```bash
file -i suspicious.jpg           # true file type
find /mnt/disk -type f -newermt "2024-01-01" ! -newermt "2024-02-01"
find /mnt/disk -iname "*.zip" -o -iname "*.kdbx" -o -iname "*.pcap"
```

---

## 5. File Carving & Deleted File Recovery

```bash
foremost -t all -i disk.dd -o out_foremost/
scalpel -c /etc/scalpel/scalpel.conf -o out_scalpel/ disk.dd
photorec /d out_photorec/ disk.dd          # interactive
bulk_extractor -o out_be/ disk.dd          # email, URL, credit card, domain
binwalk -e --run-as=root file.bin          # embedded files
testdisk disk.dd                           # recover deleted partitions
```

**Carving tips:**
- Manual carving by header/footer: JPEG `FFD8FF` → `FFD9`, PNG `89504E47` → `IEND`, PDF `%PDF` → `%%EOF`, ZIP `504B0304`.
- Find offsets with `grep -obUaP "\xFF\xD8\xFF" disk.dd`, then cut with `dd if=disk.dd bs=1 skip=OFFSET count=SIZE of=out.jpg`.
- Use `hexedit` / `bless` to fix a broken header.

---

## 6. Timeline Analysis

**With Sleuth Kit (fast):**

```bash
fls -r -m "/" -o 2048 disk.dd > body.txt
mactime -b body.txt -d -z UTC > timeline.csv
grep "2024-03-15" timeline.csv
```

**With Plaso (advanced — all artifacts together):**

```bash
log2timeline.py --storage-file case.plaso disk.dd
psort.py -o l2tcsv -w timeline_full.csv case.plaso
psort.py -o dynamic -w t.csv case.plaso "date > '2024-03-15 00:00:00' AND date < '2024-03-16 00:00:00'"
pinfo.py case.plaso
```

Filter in CSV Timeline Explorer / grep / LibreOffice. Check what happened 5 minutes before and after a suspicious event.

---

## 7. Windows Artifacts (most important)

Step-by-step commands (assuming mounted at `/mnt/disk`):

```bash
# Registry
rip.pl -r /mnt/disk/Windows/System32/config/SOFTWARE -p winver
rip.pl -r /mnt/disk/Users/USER/NTUSER.DAT -p userassist
rip.pl -r /mnt/disk/Users/USER/NTUSER.DAT -p recentdocs
rip.pl -r /mnt/disk/Windows/System32/config/SYSTEM -p usbstor
rip.pl -r /mnt/disk/Windows/System32/config/SAM -p samparse

# Event logs
evtx_dump.py Security.evtx | grep -A5 "4624"
chainsaw hunt /mnt/disk/Windows/System32/winevt/Logs/ -s sigma/ --mapping mappings/sigma-event-logs-all.yml
hayabusa csv-timeline -d /mnt/disk/Windows/System32/winevt/Logs/ -o hayabusa.csv

# Prefetch / MFT (Eric Zimmerman tools, via Wine/Windows)
PECmd.exe -d Prefetch\ --csv out\
MFTECmd.exe -f '$MFT' --csv out\

# Browser history
sqlite3 History "select datetime(last_visit_time/1000000-11644473600,'unixepoch'),url from urls order by last_visit_time desc limit 50;"

# Windows password hashes (CTF)
samdump2 SYSTEM SAM
hashcat -m 1000 hashes.txt rockyou.txt
```

### Artifact location reference

| Artifact | Location | What it reveals |
|---|---|---|
| Registry hives | `C:\Windows\System32\config\` (SAM, SYSTEM, SOFTWARE, SECURITY), `NTUSER.DAT`, `UsrClass.dat` | Users, installed programs, USB devices, run history |
| Event Logs | `C:\Windows\System32\winevt\Logs\*.evtx` | Logins (4624/4625), process creation (4688), services (7045), PowerShell (4104) |
| Prefetch | `C:\Windows\Prefetch\*.pf` | Which program ran, when, and how many times |
| $MFT / $UsnJrnl | Disk root | File creation/deletion/rename |
| LNK / Jump Lists | `...\Recent\`, `AutomaticDestinations` | Recently opened files |
| Shellbags | `NTUSER.DAT`, `UsrClass.dat` | Which folders were browsed |
| Amcache / ShimCache | `Amcache.hve`, SYSTEM hive | Executed programs, SHA1 |
| SRUM | `C:\Windows\System32\sru\SRUDB.dat` | App usage, network usage |
| Recycle Bin | `$Recycle.Bin\SID\$I*`, `$R*` | Original name/time of deleted files |
| Browser | Chrome `...\Default\History` (SQLite) | URLs, downloads, searches |

**Important Event IDs:** `4624` successful logon, `4625` failed logon, `4648` explicit credential use, `4672` admin privilege, `4688` new process, `4698` scheduled task, `7045` new service, `1102` log cleared, `4104` PowerShell script block.

---

## 8. Linux Artifacts

```bash
cat /mnt/disk/var/log/auth.log | grep -iE "failed|accepted|sudo"
last -f /mnt/disk/var/log/wtmp
lastb -f /mnt/disk/var/log/btmp
cat /mnt/disk/home/*/.bash_history
cat /mnt/disk/etc/passwd /mnt/disk/etc/shadow
ls -la /mnt/disk/etc/cron* /mnt/disk/var/spool/cron
cat /mnt/disk/home/*/.ssh/authorized_keys /mnt/disk/home/*/.ssh/known_hosts
journalctl --directory=/mnt/disk/var/log/journal --since "2024-03-15"
find /mnt/disk -perm -4000 -type f 2>/dev/null     # SUID
find /mnt/disk -newermt "2024-03-15" -type f 2>/dev/null
```

**Suspicious signs:** unusual cron jobs, new SSH keys, executables in `/tmp` or `/dev/shm`, empty/symlinked log files (`/dev/null`), mismatched log timestamps.
