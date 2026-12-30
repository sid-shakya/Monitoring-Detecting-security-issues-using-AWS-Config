# Monitoring & Detecting security issues using AWS Config

## Objective
This project shows how AWS Config records the settings of AWS resources and checks them against rules. I turned on AWS Config, then made an S3 bucket public on purpose so the rule would flag it. Once I removed the public policy, the bucket returned to a compliant state. The exercise shows why continuous monitoring matters, because a single policy statement can expose data without anyone noticing.

## Skills Learned
- Setting up AWS Config with recording settings, a service role, and a delivery bucket
- Reviewing and removing override settings that exclude IAM resources from recording
- Enabling a managed rule such as s3-bucket-public-read-prohibited
- Reading S3 Block Public Access and bucket policy settings
- Identifying a noncompliant resource and tracing it to the rule that flagged it
- Verifying a fix by re-evaluating the rule and confirming the Compliant status

## Tools Used
- AWS Management Console
- AWS Config, including its rules, resource inventory, and dashboard
- Amazon S3, including Block Public Access and bucket policies
- AWS Identity and Access Management (IAM), for the AWS Config service role

## Steps

### Part 1: Set Up AWS Config
I searched for AWS Config in the console and opened it. The home page loaded in the US East (N. Virginia) Region, and I selected Get started.

![Ref 1: AWS Config home page](images/ref1.png)
*Ref 1: AWS Config home page in the US East (N. Virginia) Region, with the Get started button.*

On the Settings page, I kept the recording strategy and continuous recording. I could not find an option called "Include global resources," so I checked the override settings instead. One override excluded all globally recorded IAM resource types from recording. I removed that override to include those resources.

![Ref 2: Settings page before the change](images/ref2.png)
*Ref 2: Settings page before my change, with the IAM override set to Exclude from recording.*

![Ref 3: Settings page after removing the override](images/ref3.png)
*Ref 3: Settings page after I removed the IAM override, showing no overrides and Choose a role from my account selected.*

When I selected Next, AWS showed an error saying the service role AWSServiceRoleForConfig already existed in my account. I did not need a new role name. I chose an existing role from my account and selected AWSServiceRoleForConfig. I kept the delivery S3 bucket name that AWS filled in.

![Ref 4: Data governance and delivery channel](images/ref4.png)
*Ref 4: Data governance and delivery channel sections, with AWSServiceRoleForConfig selected and the S3 bucket for delivery.*

I added two rules, s3-bucket-public-read-prohibited and restricted-ssh. The Review page listed the recording settings, the delivery bucket, and both rules.

![Ref 5: Review page before setup](images/ref5.png)
*Ref 5: Review page before setup, showing the recording settings, the S3 delivery bucket, and both AWS Config rules.*

After I confirmed setup, the dashboard showed that AWS was still discovering my resources. I checked again later.

![Ref 6: AWS Config dashboard after setup](images/ref6.png)
*Ref 6: AWS Config dashboard after setup, showing that resources are still being discovered.*

The Resources page listed two S3 buckets, both marked Compliant. One was the delivery bucket, and the other was the CloudTrail log bucket from an earlier lab. I had no EC2 instances in this Region, so none were listed.

![Ref 7: Resources page with two compliant buckets](images/ref7.png)
*Ref 7: Resources page showing two S3 buckets, both with a Compliant status.*

### Part 2: Create a Misconfiguration
My first attempt used the wrong bucket. I opened siddartha-bucket-lab10, which AWS Config uses for its delivery, and turned off Block all public access on it. I did not add a public policy to that bucket. This was a mistake, and I should have used my own lab bucket.

![Ref 8: Wrong bucket with Block all public access off](images/ref8.png)
*Ref 8: Permissions tab for siddartha-bucket-lab10, the AWS Config delivery bucket, with Block all public access set to Off. This was the wrong bucket.*

Next I opened my lab bucket, it481-lab10-siddartha, and edited Block public access. I unchecked Block all public access and saved the change.

![Ref 9: Block public access settings for the lab bucket](images/ref9.png)
*Ref 9: Edit Block public access page for it481-lab10-siddartha, with Block all public access unchecked before saving.*

Then I added a bucket policy with a PublicReadForLab statement. I replaced the bucket name placeholder with it481-lab10-siddartha. The Principal is set to *, which allows anyone to read the objects. This is the misconfiguration that AWS Config checks for.

![Ref 10: Bucket policy saved on the lab bucket](images/ref10.png)
*Ref 10: Bucket policy saved on it481-lab10-siddartha, showing the PublicReadForLab statement.*

### Part 3: Detect and Fix the Issue
In AWS Config, I opened Resources and filtered the list to Noncompliant. My lab bucket appeared as an S3 bucket with a Noncompliant status after the rule was re-evaluated.

![Ref 11: Noncompliant resources list](images/ref11.png)
*Ref 11: Resources list filtered to Noncompliant, showing it481-lab10-siddartha as an S3 bucket.*

The bucket's details showed that the s3-bucket-public-read-prohibited rule marked it Noncompliant. That means the bucket allowed public read access.

![Ref 12: Noncompliant rule on the lab bucket](images/ref12.png)
*Ref 12: Resource details for it481-lab10-siddartha, showing the s3-bucket-public-read-prohibited rule with a Noncompliant status.*

To fix it, I opened the bucket's Permissions tab and selected Delete under Bucket policy. AWS asked me to type confirm before it would delete the policy.

![Ref 13: Delete bucket policy confirmation](images/ref13.png)
*Ref 13: Delete bucket policy dialog, with the warning that deleting a policy cannot be undone and an empty confirmation box.*

After I confirmed, AWS showed a success message, and the bucket policy section read No policy to display.

![Ref 14: Bucket policy deleted](images/ref14.png)
*Ref 14: Bucket policy deleted from it481-lab10-siddartha, with a success message and No policy to display.*

I returned to the Resources list and re-evaluated the rule. The lab bucket was Compliant again, along with the other two buckets.

![Ref 15: Resources list after re-evaluation](images/ref15.png)
*Ref 15: Resources list after re-evaluation, showing it481-lab10-siddartha with a Compliant status.*

The rule details for the lab bucket then showed s3-bucket-public-read-prohibited as Compliant. Removing the policy fixed the public read access.

![Ref 16: Compliant rule on the lab bucket](images/ref16.png)
*Ref 16: Resource details for it481-lab10-siddartha, showing the s3-bucket-public-read-prohibited rule with a Compliant status.*
