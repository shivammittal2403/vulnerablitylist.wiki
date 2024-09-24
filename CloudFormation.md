CloudFormation: Hardcoded

Description:
In AWS CloudFormation templates, a hardcoded name refers to specifying a fixed value for resource names, such as an S3 bucket, Lambda function, or IAM role, directly within the template. Instead of allowing CloudFormation to automatically generate a unique name based on the stack and region, the name is explicitly defined by the user.

Impact:
Deployment Conflicts: Hardcoded names can lead to conflicts when attempting to deploy the same stack in multiple regions or accounts, as AWS resource names (like S3 buckets) must be globally unique.
Limited Reusability: A CloudFormation template with hardcoded names reduces its reusability. If another environment requires the same template, the hardcoded names may need to be manually adjusted, making automation more complex.
Scaling Issues: When trying to scale or create multiple instances of the same resource, the hardcoded name causes failure due to name collisions.
Security Risks: Hardcoded names in CloudFormation could lead to security oversights, where improper naming conventions expose resources to attackers who might predict resource names or roles, increasing the risk of targeted attacks.
Example:

Resources:
  MyS3Bucket:
    Type: 'AWS::S3::Bucket'
    Properties:
      BucketName: 'my-hardcoded-bucket-name'
In this example, the S3 bucket's name (my-hardcoded-bucket-name) is hardcoded. If you try to deploy this template multiple times or in different regions, you will encounter an error stating that the bucket name already exists. The issue can be resolved by removing the hardcoded value and letting CloudFormation dynamically generate a unique name.