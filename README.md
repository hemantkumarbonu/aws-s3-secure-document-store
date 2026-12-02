Secure Document Store on Amazon S3
Problem

An HR team needs to store employee documents with these requirements:

Files must be private and encrypted
A file that is overwritten or deleted by mistake must be recoverable
Old files must move to cheaper storage automatically
One file must be shared with an outsider for 10 minutes without making anything public
All access must use HTTPS
Solution

An Amazon S3 bucket with Block Public Access on, versioning, default encryption, a lifecycle rule, an HTTPS-only bucket policy, and presigned URLs for temporary sharing.

Architecture

Architecture

Feature	Setting
Bucket	hr-docs-hemant-2026
Block Public Access	On (all four options)
Versioning	Enabled
Default encryption	SSE-S3 (S3 managed keys)
Lifecycle rule	archive-old-docs
Bucket policy	Deny any request where aws:SecureTransport is false
Temporary sharing	Presigned URL valid for 10 minutes
Key concepts
Bucket / object: a container and the files inside it. S3 is private by default.
Versioning: every upload creates a new version, and a delete only adds a delete marker.
Lifecycle rule: moves objects to cheaper storage classes or deletes them after a set time.
Bucket policy: a JSON rule that controls who may do what with the bucket.
Presigned URL: a temporary link that gives access to one private object.
Minimum storage duration: Standard-IA 30 days, Glacier Flexible Retrieval 90 days. Removing objects earlier still incurs a charge for the full period.
Steps
Created a private bucket with versioning enabled and default encryption
Uploaded a document and confirmed that opening its Object URL returns AccessDenied
Uploaded a second version, deleted the file (a delete marker was added), and recovered it by removing the delete marker
Created the lifecycle rule archive-old-docs
Added a bucket policy that denies requests not using HTTPS
Shared one file with a presigned URL that expires in 10 minutes
Used the AWS CLI in CloudShell (sync, ls, cp, rm)
Emptied and deleted the bucket to avoid charges
Lifecycle rule
Setting	Value
Move current versions to Standard-IA	after 30 days
Move current versions to Glacier Flexible Retrieval	after 90 days
Permanently delete noncurrent versions	after 120 days
Delete incomplete multipart uploads	after 7 days

Objects smaller than 128 KB are not transitioned by default, so the small test files will not move. The rule configuration is what was practised.

HTTPS-only bucket policy
json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::BUCKET-NAME",
        "arn:aws:s3:::BUCKET-NAME/*"
      ],
      "Condition": {
        "Bool": { "aws:SecureTransport": "false" }
      }
    }
  ]
}
AWS CLI commands used (CloudShell)
bash
aws s3 presign s3://BUCKET-NAME/salary-policy.txt --expires-in 600   # temporary link, valid 600 seconds
aws s3 sync docs s3://BUCKET-NAME/policies/                          # upload a local folder
aws s3 ls s3://BUCKET-NAME/ --recursive --human-readable             # list all objects
aws s3 cp s3://BUCKET-NAME/policies/leave.txt .                      # download a file
aws s3 rm s3://BUCKET-NAME/policies/travel.txt                       # remove a file (adds a delete marker)
Screenshots

Bucket with versioning enabled and default encryption:
<img width="1360" height="630" alt="Screenshot 2026-12-01 155525" src="https://github.com/user-attachments/assets/720a8d62-efa2-447c-80c5-aa0944c500f1" />
Bucket settings

Object URL returns AccessDenied (objects are private):

Access denied
<img width="1365" height="679" alt="Screenshot 2026-12-02 154019" src="https://github.com/user-attachments/assets/5a629faa-a443-4086-83bc-3d6324cca395" />

Two versions of the same file:

Versions
<img width="1353" height="680" alt="Screenshot 2026-12-02 155855" src="https://github.com/user-attachments/assets/4566eccd-726a-45b6-b623-933a1e1200d3" />

File restored after removing the delete marker:

File restored

Lifecycle rule:

Lifecycle rule
<img width="1365" height="681" alt="Screenshot 2026-12-02 164128" src="https://github.com/user-attachments/assets/3671456f-70fe-4932-b0e1-9687e3cdf751" />

HTTPS-only bucket policy:

Bucket policy
<img width="1365" height="633" alt="Screenshot 2026-12-02 165118" src="https://github.com/user-attachments/assets/6bce092d-110e-4e22-be5b-47f4624272fa" />

File opened through a presigned URL:

Presigned URL
<img width="1365" height="671" alt="Screenshot 2026-12-02 172316" src="https://github.com/user-attachments/assets/97dc2647-f2eb-4d3c-b14d-c9d2645264d2" />


CLI listing in CloudShell:

CLI listing
<img width="1365" height="510" alt="Screenshot 2026-12-02 173649" src="https://github.com/user-attachments/assets/a04d9212-7bf7-4f65-993d-260cff772c1d" />


Problems I faced and how I fixed them
Problem	Cause	Fix
The console warned about the lifecycle deletion period	Noncurrent versions were set to expire at 60 days, shorter than the 90-day minimum storage duration for Glacier	Changed it to 120 days
The presigned URL opened a blank page	The uploaded file was empty	Re-created the file with text and uploaded it again as a new version
What I learned
S3 is private by default, and Block Public Access adds another layer of protection
How versioning and delete markers allow recovery from mistakes
Why lifecycle rules must respect minimum storage durations
How a bucket policy can enforce HTTPS
How to share one private file temporarily with a presigned URL
How to manage S3 from the AWS CLI
Clean up

Emptied the bucket (which removes all versions and delete markers) and deleted it. S3 has no servers, so nothing else was left running.

Tools

AWS (S3, CloudShell), AWS CLI
