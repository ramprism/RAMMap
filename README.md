# RAMMap 1.63 Download for Windows (x64)

![version](https://img.shields.io/badge/version-1.63-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-720_KB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

RAMMap shows how Windows splits physical memory between processes, the file cache, the kernel, drivers and the standby list — the view Task Manager does not give you.

<p align="center">
  <a href="https://github.com/ramshift/RAMMap/releases/tag/1.63" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-RAMMap_1.63_%C2%B7_720_KB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download RAMMap">
  </a>
</p>

| Version | OS | License | Size | SHA-256 |
|---|---|---|---|---|
| 1.63 | Windows 10 / 11, Server 2016+ (x64) | Free (Microsoft Sysinternals) | 720 KB | Published in the release assets (`SHA256SUMS.txt`) |

## Key Features

The program reads memory counters and lays them out on eight tabs. Each tab answers a different question, and knowing which one to open saves most of the guesswork:

| Tab | Question it answers |
|---|---|
| Use Counts | Where is memory going, by category and paging list |
| Processes | Working set size per process |
| Priority Summary | How much standby memory sits at each priority |
| Physical Pages | Which physical frames hold which data |
| Physical Ranges | Address ranges by type |
| File Summary | Cached file data by file |
| File Details | Per-file pages, including mapped and standby |
| AWE | Address Windowing Extensions allocations |

A typical session starts on **Use Counts**: total, cached, free, hardware reserved. If cached is large and free is small, the machine is using RAM as a file cache, which is normal. If driver locked or kernel memory grows over days, the next stop is **Processes** and a driver verifier, not a cleaner. One snapshot is a photograph; two snapshots taken an hour apart are a trend, and trends are what diagnosis needs.

Reading the numbers takes a little practice. **Cached** includes standby pages that hold file data and are dropped on demand; it is not wasted memory. **Free** is memory with nothing in it, and Windows tries to keep it small on purpose. **Hardware reserved** is address space the firmware keeps for devices and cannot be used by the OS. **Driver locked** is memory pinned by kernel drivers, and a value that climbs for days points at a leak. Compare two snapshots a few hours apart rather than trusting one screen: a single reading tells you the shape, a pair tells you the direction.

The tools menu carries the actions people ask about:

- **Empty Working Sets** frees pages from process working sets.
- **Empty System Working Set** drops the system cache.
- **Empty Modified Page List** flushes dirty pages to disk.
- **Empty Standby List** drops cached file data that is not in use.

All four are temporary measures. Windows refills the cache as soon as applications read files again.

## Works with

| | |
|---|---|
| OS | Windows 10, Windows 11, Windows Server 2016 and newer |
| Architecture | x64 (x86 build included) |
| RAM | Any; the tool reports what is installed |
| Disk | ~2 MB for the unpacked files |
| Rights | Administrator; the tool reads kernel counters |
| Install | None; portable archive |

## Install

1. Download `RAMMap.zip` and extract it to a folder such as `C:\Tools\RAMMap`.
2. Right-click `RAMMap64.exe` and choose **Run as administrator**.
3. Accept the licence prompt.
4. Read **Use Counts** first, then switch tabs as needed.
5. Use **File → Save** to capture the current state, or **File → Load** to compare with a later snapshot.

No service, no driver, no registry changes. Deleting the folder removes the tool.

## Silent install

There is no installer. For scripts, use the command-line switches:

```cmd
RAMMap64.exe -Ew
RAMMap64.exe -Et
RAMMap64.exe -Em
```

| Switch | Action |
|---|---|
| `-Ew` | Empty working sets |
| `-Es` | Empty system working set |
| `-Em` | Empty modified page list |
| `-Et` | Empty standby list |
| `-E0` | Empty priority 0 standby list |
| `-R` | Refresh counters |

Each call needs an elevated context; run it from a scheduled task with the highest privileges, not from a user logon script.

## Verify the download

```powershell
Get-FileHash .\RAMMap.zip -Algorithm SHA256
```

Compare the value with `SHA256SUMS.txt` in the release assets. The executables inside are signed by Microsoft; check the signature in file properties if the hash matches but Windows still warns.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| “Unable to open” on launch | Not elevated | Run as administrator |
| Numbers do not add up | Hardware reserved memory is excluded from some views | Check **Use Counts → Hardware Reserved** |
| Standby memory returns in minutes | Windows rebuilds the cache | Expected; emptying is temporary |
| Empty Standby List greyed out | Running without admin rights | Relaunch elevated |
| Tool shows less RAM than installed | 32-bit build on a 64-bit system | Use `RAMMap64.exe` |
| System feels slower after clearing | Cache was dropped | Reboot, or let Windows refill the cache |

## FAQ

**Does RAMMap free memory permanently?**
No. It drops caches and working sets at the moment you ask; Windows fills them again as programs run.

**Is it safe to empty the standby list?**
It is safe but rarely useful. The standby list is cached file data, and dropping it forces the system to read those files from disk again.

**Can it find a memory leak?**
It shows which process grows over time. Confirming a leak needs a longer capture with Performance Monitor or poolmon.

**Does it need an install?**
No. Extract the archive, run the executable as administrator, delete the folder when done.

Extract the archive, run the 64-bit executable as administrator, and open the Use Counts tab first.
