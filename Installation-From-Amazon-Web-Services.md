1. Find the Clickberry Video Encoder in AWS Marketplace.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.35.37 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.35.37 PM.png?raw=true)

    Read the description, review the different options and click *Continue* button.

2. On the next page select *Manual Launch*. It allows us to specify IAM role to access required AWS resources.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.35.50 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.35.50 PM.png?raw=true)

    Select pricing options and select the required AWS region, then click *Launch with EC2 Console* button for corresponding region.

3. Select required instance size (m4.large is the smallest one with the good network performance).

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.36.23 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.36.23 PM.png?raw=true)
    
4. Configure instance details.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.36.55 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.36.55 PM.png?raw=true)

    * Select number of instances. For high performance you can create cluster. 
    * Specify IAM role to access required AWS resources or click *Create new IAM role* (we will create new one in the next step).
 
5. Specify IAM role name.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.08 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.08 PM.png?raw=true)

6. Select *Amazon EC2* role type by clicking corresponding *Select* button.
    
    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.13 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.13 PM.png?raw=true)

7. Attach two required policies:

    One to access SQS service
    
    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.22 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.22 PM.png?raw=true)

    One to access S3 service

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.32 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.32 PM.png?raw=true)
    
8. Review new role details and click *Create* button

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.36 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.37.36 PM.png?raw=true)

9. Go back to the instance details wizard and click refresh icon next to IAM role. 

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.38.09 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.38.09 PM.png?raw=true)

    Then select the newly created role and click *Add Storage* button.

10. Select storage type and size. By default 100GB cheap magnetic storage is used.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.38.31 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.38.31 PM.png?raw=true)

11. Tag instance.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.38.39 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.38.39 PM.png?raw=true)

12. Configure security group and open HTTP 80 port.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.39.24 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.39.24 PM.png?raw=true)

    Click *Review and Launch*.

13. Review all parameters and click *Launch* button.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.41.13 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.41.13 PM.png?raw=true)

14. Select existing key pair or create new one.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.41.26 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.41.26 PM.png?raw=true)

15. Your instances are scheduled for launching.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.41.57 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.41.57 PM.png?raw=true)

16. You can see instances in the EC2 console.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.44.02 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.44.02 PM.png?raw=true)

17. We need to create storage for our videos. Go to S3 console to create new S3 bucket.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.44.26 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.44.26 PM.png?raw=true)

18. Create new bucket.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.45.34 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.45.34 PM.png?raw=true)
    
19. We also need to handle concurrent queue of video encoding tasks. Go to SQS console to create new queue.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.45.54 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.45.54 PM.png?raw=true)
    
20. Give the name to the queue and click *Create Queue* button.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.46.01 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 4.46.01 PM.png?raw=true)

21. Go back to EC2 console to check whether all instances are ready.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.09.53 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.09.53 PM.png?raw=true)

22. Select one instance and open it in new browser tab using it's public IP.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.10.01 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.10.01 PM.png?raw=true)

23. After a few seconds you should see *Settings* page.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.10.46 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.10.46 PM.png?raw=true)

    Specify SQS name and S3 bucket name and click *Save* button. Do it for all installed instances to work together in **cluster mode**.

24. You will be redirected to the home page.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.12.12 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.12.12 PM.png?raw=true)
    
    It is an example page for testing video encoding. You can manually select the video file, adjust parameters and click *Upload button*.

25. The video uploading started.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.12.29 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.12.29 PM.png?raw=true)

26. As soon as video is uploaded and video/audio parameters are verified, URLs for encoded videos will be generated and shown below the form.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.14.23 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.14.23 PM.png?raw=true)

    The encoding process is started on all the installed instances. You can use this links to get the encoded videos as soon as they are encoded and uploaded to the S3 bucket.

27. The Video Encoder has a HTTP REST API for using from applications. You can find code examples below the form.

    [![](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.31.25 PM.png?raw=true)](../blob/master/wiki/images/aws/Screen Shot 2015-11-02 at 5.31.25 PM.png?raw=true)

28. If you have any questions [contact us](../wiki/#contacts).