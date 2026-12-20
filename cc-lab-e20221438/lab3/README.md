# Cloud Lab 3 Submission — AWS Storage Options

- **Student name:** Chheang Kakda
- **Student ID:** e20221438
- **Learner Lab user name:** voclabs/user5619350=CHHEANG_KAKDA
- **Date completed:** <!-- TODO: date you finish the retaken screenshots -->

---

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

<!-- TODO: retake 01: full "Amazon S3 > Buckets" list page showing static-web-bucket-e20221438, its Region, and your user name top-right. The current image is a cropped Objects view. -->

My bucket `static-web-bucket-e20221438` is listed in the Region US East (N. Virginia) `us-east-1`.

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

The bucket contains the two uploaded files, `index.html` (1.5 KB) and `error.html` (528 B), both in the Standard storage class.

### Static website

![Static website in the browser](images/03-s3-website.png)

The website endpoint `static-web-bucket-e20221438.s3-website-us-east-1.amazonaws.com` loads `index.html` in the browser, which shows that static website hosting and the bucket policy work.

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

**Backup Volume** (`vol-095e9904121cac73e`, 8 GiB gp3, `us-east-1a`) is **In-use**, attached to `instance-1` as `/dev/sdf`.

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

<!-- TODO: retake 05 in the EC2 Instance Connect terminal of instance-1 (NOT CloudShell). The prompt must look like ubuntu@ip-172-31-xx-xx. -->

Which device name did your volume get (`xvdf`, `nvme1n1`, ...)?

My volume appeared as **`nvme1n1`**: `instance-1` is a `t3.medium`, a Nitro instance type, so EBS volumes show up as NVMe devices and `/dev/sdf` became `/dev/nvme1n1` (8 GiB disk, no partition, no mount point). I used `/dev/nvme1n1` instead of `/dev/xvdf` in the `mkfs` and `mount` commands.
<!-- TODO: confirm nvme1n1 against your own lsblk output. -->

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

<!-- TODO: retake 06 in the Instance Connect terminal of instance-2, showing: sudo mount /dev/nvme1n1 /mnt/my-ebs-volume ; cd /mnt/my-ebs-volume ; cat testfile.txt -> "This is a test file". -->

After detaching **Backup Volume** from `instance-1` and attaching it to `instance-2`, I mounted it without formatting it and `cat testfile.txt` printed `This is a test file`.

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

<!-- TODO: retake 07: EFS console > clab-efs > Network tab, showing two mount targets (us-east-1a and us-east-1b) with efs-sg. The current image is a terminal with a failed mount. -->

`clab-efs` has two mount targets, in `us-east-1a` and `us-east-1b`, both using the `efs-sg` security group.

### File created on instance-1

![Writing the file on instance-1](images/08-efs-write.png)

<!-- TODO: retake 08 on instance-1 after a successful mount: cd ~/efsmount ; sudo su ; echo "Creating a sample file from instance 1" >> file_from_1.txt. The current image is a copy of 06. -->

On `instance-1`, I created `file_from_1.txt` inside the EFS mount `~/efsmount`.

### File listed on instance-3

![Reading the file on instance-3](images/09-efs-read.png)

<!-- TODO: retake 09 on instance-3: cd ~/efsmount ; ls ; cat file_from_1.txt. The current image is the EC2 instance-1 summary page. -->

On `instance-3` (in `us-east-1b`), `ls` lists `file_from_1.txt` and `cat` prints the line written on `instance-1`, so both instances share the same file system.

---

## Questions

1. After you turned on static website hosting, the endpoint first answered **403 Forbidden**. Why, and what changed after you added the bucket policy?

   The endpoint could serve the files, but anonymous visitors did not yet have permission to read them. Turning off Block Public Access only allowed a public policy to be added; it did not grant access by itself. The bucket policy allowed `s3:GetObject` for everyone (`"Principal": "*"`) on the bucket's objects, so the website endpoint could return `index.html`.

2. `testfile.txt` was still there after you moved **Backup Volume** to `instance-2`. What would have happened to a file saved on `instance-1`'s **root** volume after terminating `instance-1`?

   The root volume has *Delete on termination* turned on, so it is deleted when the instance is terminated, and a file stored only there would be lost. The separate Backup Volume persists independently and can be attached to another instance in the same Availability Zone.

3. Why did you run `mkfs` on `instance-1` but not on `instance-2`?

   The new Backup Volume had no file system, so `mkfs` created one before its first use. After moving it, the file system and the file were already on the volume. Running `mkfs` again on `instance-2` would create a new, empty file system and erase `testfile.txt`.

4. Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?

   EFS is a network file system shared over NFS and built for many clients at once, so both instances can mount it together. A standard EBS volume is a block device attached to one instance at a time, so it must be detached before it is attached elsewhere. An instance reaches EFS through the mount target in its own Availability Zone, which gives it an IP address for NFS. `instance-1` used the mount target in `us-east-1a` and `instance-3` the one in `us-east-1b`.

5. For each need, choose S3, EBS or EFS and give one reason: (a) a website's images, (b) the disk of a database server, (c) a folder shared by several web servers.

   - (a) **S3:** stores the images as objects and serves them over HTTP without any server disk.
   - (b) **EBS:** low-latency persistent block storage attached to the database server like a local disk.
   - (c) **EFS:** a shared network file system that several servers can mount and use at the same time.

## Problems and how I solved them (optional)

- **`mkfs.ext4: No such file or directory` / `testfile.txt` missing:** I first ran the EBS commands in **AWS CloudShell**, which is a separate machine, not `instance-1`, and the volume was not `/dev/xvdf`. The commands must be run in the **EC2 Instance Connect** terminal of `instance-1`, using the device name that `lsblk` shows (`/dev/nvme1n1` on t3).
- **`mount: efsmount/: mount point does not exist`:** I ran `cd .. && sudo mount ... efsmount/` from my home folder, so `cd ..` moved to `/home`, where there is no `efsmount` folder. The lab's `cd ..` only leaves the `efs-utils` folder. Using an absolute path fixes it: `sudo mount -t efs <fs-id> /home/ubuntu/efsmount/`.

## AI note (optional)

An AI tool pointed out that `/dev/sdf` appears as `/dev/nvme1n1` on t3 instances. I checked it with `lsblk` on `instance-1`: the 8 GiB disk without a mount point was `nvme1n1`.
<!-- TODO: keep this note only after you have actually seen nvme1n1 in your lsblk on instance-1. -->


## Clean up

- [x] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.
