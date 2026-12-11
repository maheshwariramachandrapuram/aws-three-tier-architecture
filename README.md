
## AWS Infrastructure Progress

### 1. Networking Setup
- Created a custom VPC.
- Configured public and private subnets across two Availability Zones.
- Created and attached an Internet Gateway.
- Configured route tables.
- Created three security groups:
  - alb-sg
  - app-sg
  - db-sg

### 2. Database Layer
- Created an Amazon RDS DB subnet group:
  - Name: aws-three-tier-db-subnet-group
- Created an Amazon RDS MySQL database.
- Database identifier: database-1
- Engine: MySQL 8.4
- Instance class: db.t4g.micro
- Storage: 20 GiB
- Multi-AZ: Disabled
- Database status: Available

### 3. Application Layer Preparation
- Created an EC2 Launch Template.
- Launch Template: aws-three-tier-app-template
- AMI: Amazon Linux 2023
- Instance type selected: t3.micro
- Prepared the application server configuration.

### 4. GitHub Documentation
- Created project repository.
- Documented infrastructure progress.
- Pushed changes using Git.

### 5. Pending Tasks
- Verify VPC consistency across AWS resources.
- Verify RDS security group configuration.
- Launch EC2 instances in private application subnets.
- Configure the Application Load Balancer.
- Configure target groups and health checks.
- Connect the application to RDS MySQL.
- Configure HTTPS using AWS Certificate Manager.
- Test the complete three-tier architecture.

