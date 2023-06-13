#AWS Backup

*You can use the AWS Backup service to store backups in the AWS Cloud.

*AWS Storage GATEWAY
-On-premises data sources
-Cloud data sources

*It's simply acting as a gateway or a proxy to store those backups in the cloud.

*Now, you can backup a number of AWS items using AWS Backup, including EBS volumes used by EC2 instances or virtual machines. You can also backup RDS databases, DynamoDB, and even Amazon Elastic File System, or EFS

*Now, in order to configure this, you need to create a backup plan that has scheduling, retention, and even options to add tags to the recovery points that are stored as backups.

#Configure AWS Backup

-Create backup plan
-Assign AWS resources to backup plan 
-Monitor backup activity

#Configure Backup

*using GUI search -Backup
-click on backup vault

-Create backup plan (give name and rule name)
Backupplan2 Rule1
-schedule 
-cron (old way of scheduling task using linux)
-Backup window 
-Backup vault
-Assign resources 

-plan is created

##Restore from Backup

-After you've configured AWS Backup and you have some backups stored in the cloud, you can restore from them

-search backup

-Get information from dashboard

-Protected resources(backed up) choose any and restore

#S3 Block Public Access

-S3 (contains list of buckets )
-for existing bucket check permissions tab we might add multiple accounts 
-in bucket policy we can add policy


#S3 Bucket Encryption and the CLI

>aws s3 cp s3://test22222ddfva/Project_A.txt s3://test22222ddfva/Project_A.txt --sse AES256

-copying item and changing its attribute

*To apply encryption over the folder use the following command-
s3://test22222ddfva/s3://test22222ddfva/ --recursive --sse AES256.

#S3 Bucket encryption using PowerShell-

-Open powerShell

Set-S3BucketEncryption -BucketName test22222ddfva -ServerSideEncryptionConfiguration_ServerSideEncryptionRule @ {ServerSideEncryptionByDefault=@ {ServerSideEncryptionAlgorithm=”AES256"}}

#S3 Version Control

So, if I click Show then I'm going to see any versions that might be applicable, I can see the date and timestamp. So, if I click, let's say on this older date and timestamp, and if I click Open, it's our version of that file with the text Original in it. Now, let's go back to our bucket. Let's go back to showing those items. Now, if I click on the next version of it, notice it gets assigned a Version ID automatically and, of course, as we can see, this is for project_A txt. If I click on the next version of that and click Open, notice we've got Changed. So, our bucket is now retaining multiple versions of the same file. So, if we decide, well, this is the file I want to work with, then you simply download it and work with it as you need to work with it in whichever app makes the most sense.

10. Video: S3 Cross Region Replication

*You can enable AWS S3 bucket Cross-Region Replication to increase the availability of data stored in the S3 bucket

*Cross-Region Replication allows you to essentially create a replica or copy of the contents of an entire bucket

*Now, the benefit is that if we experience some kind of a regional outage or disaster due to weather or anything of that nature, then we've got a copy of the data elsewhere

*Well, you need to have Versioning enabled if you want to enable Cross-Region Replication

*o, you can do that by creating the rule by disabling it and then enabling it when you want it to be in effect. So, I'm okay with this enabled. Here's a summary of my selections. I'm not going to change anything, I'm just going to click Save. And we can see that replication has been configured successfully. So, we can see our source bucket. So, here's our source bucket name. We can also see the source region, which, in this case, is Ireland. The destination bucket, which can have a totally different name, and it does, is in a different region. It's in Canada (Central). Now, if you're wondering how long will it take before my objects are replicated to the target bucket, well, if you scroll down, you're going to see the rule we created, Rule1.

And we did not enable Replication time control, because it says Disabled. But, if we had done it, you'll see here with the information icon, it'll replicate the majority of the contents of your bucket within 15 minutes if you enable the Replication time control option. Also, when you're looking at the Management tab here for the source bucket, then you'd be able to go to Metrics. And you would be able to monitor this by clicking Replication to see how it's doing, how it's moving along, but because we haven't enabled time control in our rule, Rule1, this is not available.


#Content Delivery Networks


*One way to speed up access to web content is to use a content delivery network, otherwise called a CDN

*S3 bucket content
*HTTP web sever content
*Static and dynamic content
*Streaming directly from s3 buckets

-Cloudfront is designed to reduce network latency.

#Deploying AWS Cloudfront

-We need to Create Distribution

-You've got two types of delivery methods. You can use Web for standard web content over HTTP or HTTPS.

-So, we've got a number of options. The point is we can go back and make changes as needed. But back here under General, the other thing to bear in mind is that it assigns a Domain Name. This Domain Name is what you're going to have to refer to in the URL to point to content that is cached in this CloudFront distribution. So, that's going to be important depending on how you're using this. Like, for a user-facing web application, you might have to change some of the URL references so they use CloudFront URLs instead of the original URLs.
























