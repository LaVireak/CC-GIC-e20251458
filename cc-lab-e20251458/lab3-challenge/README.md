# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

- **Student name:** La Vireak
- **Student ID:** e20251458
- **Learner Lab user name:** LA_VIREAK
- **Bucket name:** clab-datastore-655537456849
- **Date completed:** 2026-12-01

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

The `Resource` line:

```json
"Resource": "arn:aws:s3:::clab-datastore-655537456849/public/*"
```

The `/public/*` at the end means the `s3:GetObject` permission covers only objects whose key starts with `public/`. Objects at the root or under any other prefix are not matched, so they stay private.

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

---

## Questions

1. You turned off parts of **Block Public Access** for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?

   Block Public Access would have rejected a bucket policy that grants public read, so I turned off the two settings about bucket policies. I left the two ACL settings on, which means an ACL still cannot make anything public. Objects outside `public/` stay safe because S3 denies by default and my only `Allow` is limited to `public/*`. I tested it: `public/index.html` loaded in the browser, and `private.txt` at the root returned AccessDenied.

2. What is a **noncurrent version**? Give an example from your own test.

   A noncurrent version is an older copy of an object that is kept after a newer one replaces it, when versioning is on. In my test I enabled versioning and uploaded `public/index.html` again. The upload from 11:20:33 became the current version, and the one from 11:10:38, shown with version ID `null` because it was uploaded before versioning, became noncurrent.

3. Why move noncurrent versions to S3 Standard-IA instead of deleting them?

   Old versions are rarely read, but I may need one to undo a bad edit or recover a page. Deleting them would lose that history. Standard-IA keeps them available right away at a lower storage price. It charges for retrieval and has a 30-day minimum, which suits files that are seldom opened.

## AI note (optional)

An AI assistant pointed out that my first `private.txt` had been uploaded inside `public/`, so it was publicly readable, and that an AccessDenied on the root address proved nothing while no file was there. I checked the object list, uploaded `private.txt` to the root, deleted the copy in `public/`, and tested the address again.

## Clean up

- [x] All object versions deleted and the bucket deleted.
