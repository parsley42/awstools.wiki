```yaml
# Common configuration variables
vars:
  dnsDomain: aws.foo.org
ec2:
  SearchPath:
  - ec2
  - ../aws-common/ec2
cfn:
  SearchPath:
  - cfn
  - ../aws-common/cfn
```