# 大雑把な仕様

- VPC
  - subnet
    - private
    - public
- EC2
  - c3 / c4 family only
  - Auto Scaling Groups
    - min 1
  - Scaling Plan
    - CloudWatch Metrix
      - CPU Utilization >= 60%
  - Elastic Load Balancing
- RDS
  - Engine:Aurora
  - r3.large ~
  - Multi-AZ
- Code Depoly
- Code Commit
- Route53
- CloudWatch
  - Alarm
- S3
  - Media upload
  - SnapShot

###Optional(なくても動く)
- Cloudfront
- AWS WAF
- ElastiCache

###cfn-jinkeiから流用できそうなもの
- vpc/： Private Subnetの設定追加
- single/elb.rb： Auto Scalingの設定追加
- params_keypair.rb: keypair設定
- map_az_all.rb: AZ定義用なのでそのまま
