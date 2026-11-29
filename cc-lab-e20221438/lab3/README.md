# Cloud Lab 3 Submission — AWS Storage Options

- **Student name:** Chheang Kakda
- **Student ID:** e20221438
- **Learner Lab user name:** voclabs/user5619350=CHHEANG_KAKDA
- **Date completed:** In progress; S3 evidence shown is dated 2026-11-29

## Part 2.1 — Amazon S3

### Bucket list

<img src="images/01-s3-bucket-list.png" alt="S3 bucket list" width="100%">

Bucket name: `static-web-bucket-e20221438`

[This supplied image is a cropped bucket Objects view, not the bucket list page; replace it with a full bucket list screenshot before submission.]

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

The objects screenshot shows both files in the bucket. The upload status screenshot also confirms the upload succeeded:

![S3 upload status](images/s3-upload-status.png)

### Static website

![Static website in the browser](images/03-s3-website.png)

The supplied browser screenshot shows the site at `static-web-bucket-e20221438.s3-website-us-east-1.amazonaws.com`.

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

Which device name did your volume get (`xvdf`, `nvme1n1`, ...)?

[Complete this after capturing `lsblk` on instance-1. The supplied `lsblk` image appears to be from CloudShell and does not show the lab's Backup Volume.]

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

[Complete after successfully mounting Backup Volume on instance-2 and reading `testfile.txt`. The supplied terminal screenshot shows a failed mount and missing file.]

---

## Part 2.3 — Amazon EFS

### File system and mount targets

<img src="images/07-efs-file-system.png" alt="clab-efs and its mount targets" width="100%">

### File created on instance-1

<img src="images/08-efs-write.png" alt="Writing the file on instance-1" width="100%">

### File listed on instance-3

<img src="images/09-efs-read.png" alt="Reading the file on instance-3" width="100%">

[Complete the EFS tasks and add the three screenshots above.]

---

## Questions

1. **After you turned on static website hosting, the endpoint first answered 403 Forbidden. Why, and what changed after you added the bucket policy?**

   The endpoint could serve the files, but public users did not yet have permission to read them. Turning off Block Public Access did not itself grant access. The bucket policy allowed `s3:GetObject` on the bucket's objects, so the website endpoint could return `index.html`.

2. **`testfile.txt` was still there after you moved Backup Volume to `instance-2`. What would have happened to a file saved on `instance-1`'s root volume after terminating `instance-1`?**

   The root volume is configured to be deleted when its instance is terminated, so a file stored only there would be deleted too. The separate Backup Volume persists independently and can be attached to another compatible instance in the same Availability Zone.

3. **Why did you run `mkfs` on `instance-1` but not on `instance-2`?**

   The new Backup Volume had no filesystem, so `mkfs` created one before its first use. After moving it, the filesystem and file were already on the volume. Running `mkfs` again on `instance-2` would recreate the filesystem and erase the existing data.

4. **Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?**

   EFS is a network file system designed for concurrent NFS access, so both instances can mount it at once. An EBS volume is a block device normally attached to one instance at a time, so it must be detached before moving it. EFS mount targets provide network endpoints in selected Availability Zones; the instances need network reachability to a mount target.

5. **For each need, choose S3, EBS or EFS and give one reason: (a) a website's images, (b) the disk of a database server, (c) a folder shared by several web servers.**

   - (a) **S3:** stores image objects and serves them over HTTP without attaching a disk to a server.
   - (b) **EBS:** provides persistent block storage that can be attached as a database server's disk.
   - (c) **EFS:** provides a shared network file system that multiple servers can mount concurrently.

## Problems and how I solved them (optional)

[Add any problems encountered during the lab and how you resolved them.]

## AI note (optional)

[If applicable, note one AI suggestion and how you checked it.]

## Clean up

- [ ] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [ ] `clab-efs` and **Backup Volume** deleted.
- [ ] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [ ] S3 bucket emptied and deleted.


