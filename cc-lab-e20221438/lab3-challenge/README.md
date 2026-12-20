# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

- **Student name:** Chheang Kakda
- **Student ID:** e20221438
- **Learner Lab user name:** voclabs/user5812443=CHHEANG_KAKADA_2
- **Bucket name:** `clab-datastore-e20221438`
- **Date completed:** 2026-12-20

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

The bucket `clab-datastore-e20221438` is in US East (N. Virginia) `us-east-1`.

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

Object Ownership is set to **Bucket owner preferred** with **ACLs enabled**, so the bucket owner owns every object uploaded to the bucket.

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

The line `"Resource": "arn:aws:s3:::clab-datastore-e20221438/public/*"` limits the policy. It allows `s3:GetObject` for everyone (`"Principal": "*"`), but only on object keys that start with `public/`. No statement allows access to any other key, so objects at the bucket root or in other prefixes stay private: `public/index.html` opens through its object URL, and an object at the root returns **AccessDenied**.

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

Bucket Versioning is **Enabled**, so overwriting or deleting an object keeps its earlier versions.

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

The lifecycle rule applies to **all objects in the bucket** and moves **noncurrent versions** to **S3 Standard-IA** 30 days after they become noncurrent.

---

## Questions

1. **You turned off parts of Block Public Access for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?**

   Block Public Access overrides every policy: with *Block public access granted through new/any public bucket policies* on, S3 refuses to save a policy with `"Principal": "*"`. I turned those settings off so the public-read policy could be saved and take effect. It is still safe because Block Public Access only *allows* public access; it does not grant it. The only thing that grants public access is my policy, and its `Resource` covers only `public/*`. S3 denies by default, so every other object still needs credentials from my account.

2. **What is a noncurrent version? Give an example from your own test.**

   When versioning is on and an object is overwritten, the new upload becomes the **current version** and the previous one is kept as a **noncurrent version** with its own version ID. In my test I uploaded `public/index.html` ("Version 1 - first draft.", 753 B), changed the page and uploaded it again under the same key ("Version 2 - updated offers.", 756 B). The **Versions** tab of `public/index.html` listed two versions (screenshot 4): the new one is the current version and is what the object URL serves (screenshot 3b shows "Version 2"), and the first one is noncurrent.

3. **Why move noncurrent versions to S3 Standard-IA instead of deleting them?**

   The content team wants old versions kept so a page can be restored after a bad update, but they are rarely read. S3 Standard-IA stores them for a lower price per GB than S3 Standard, with a retrieval fee and a 30-day minimum storage time. That fits data kept for safety and rarely accessed. Deleting them would save more but would remove the history the team needs.

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] All object versions deleted and the bucket deleted.
