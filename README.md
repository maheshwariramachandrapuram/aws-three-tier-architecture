## Security Groups

Created three security groups for the AWS three-tier architecture:

### 1. alb-sg
- Allows inbound HTTP traffic on port 80.
- Source: 0.0.0.0/0
- Attached to the Application Load Balancer.

### 2. app-sg
- Allows inbound HTTP traffic on port 80.
- Source: alb-sg.
- Used by application servers.

### 3. db-sg
- Allows inbound MySQL traffic on port 3306.
- Source: app-sg.
- Used by the database layer.
