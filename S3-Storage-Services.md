## Amazon S3
Amazon S3 is more complicated to setup and create the correct permissions. We recommend Backblaze for ease and price.

## Backblaze
1. Sign up for an account at [https://www.backblaze.com/](https://www.backblaze.com/)
2. Create a bucket. You can keep it as a private bucket
3. Set the bucket CORS rules. Either "Share everything in this bucket with all HTTPS origins
", or set the origin. See https://www.backblaze.com/docs/cloud-storage-cross-origin-resource-sharing-rules#cors-rule-structure
4. Create an application key to access the bucket
   1. Go to Account > Application keys
   2. Click Add a New Application Key
   3. Create the key
![image](https://github.com/DiscipleTools/disciple-tools-storage/assets/24901539/6c0cc48a-ec87-4a0b-a710-187ce96fce17)
   4. Copy the keyID and the ApplicationKey to Use in D.T

 
Ensure sufficient CORS permissions have been applied to target Backblaze bucket, as shown below:

![5](https://github.com/DiscipleTools/disciple-tools-storage/raw/master/documentation/readme/imgs/5.png)

