# Incident 01: Application Crash Due to Disk Space Exhaustion (LVM)

## Symptom
Running `./kihei` crashes immediately with a Go runtime panic:

```text
panic: exit status 1

goroutine 1 [running]:
main.main()
        ./main.go:64 +0x47d
```

The binary executes a subprocess that exits with status 1, without printing the underlying error.

## Investigation

1. Checked system calls with `strace -f ./kihei` to see why the child process failed:
   ```text
   fallocate: fallocate failed: No space left on device
   ```
2. Checked disk usage with `df -h`:
   ```text
   /dev/nvme0n1p1   7.7G  6.7G  576M  93% /
   ```
   Root partition only had 576M available. Running `./kihei -v` confirmed it tries to allocate a 1.5G file under `/home/admin/data`.
3. Checked available block devices with `lsblk`:
   ```text
   nvme1n1     1G  disk
   nvme2n1     1G  disk
   nvme0n1     8G  disk
   └─nvme0n1p1 7.9G part /
   ```
   Two unmounted 1G NVMe disks were attached to the machine.

## Root Cause
`/home/admin/data` resides on the root filesystem (`/`), which only had 576M free. Because a single 1G disk is still smaller than the required 1.5G file, the two unallocated disks needed to be pooled together using LVM.

## Resolution

Pooled `nvme1n1` and `nvme2n1` into a single 2G logical volume and mounted it to `/home/admin/data`:

```bash
# 1. Initialize raw disks as LVM Physical Volumes
sudo pvcreate /dev/nvme1n1 /dev/nvme2n1

# 2. Combine PVs into a single 2G Volume Group
sudo vgcreate vg_data /dev/nvme1n1 /dev/nvme2n1

# 3. Carve out a Logical Volume using all available space in the VG
sudo lvcreate -l 100%FREE -n lv_data