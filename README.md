# aws-three-tier-architecture
Highly available three-tier web app on AWS (VPC, ALB, EC2 Auto Scaling, RDS MySQL), built via the console
## Setup

### IAM Role
I created an IAM role named `ec2-three-tier-access` for the EC2 instances.
It lets them download code from S3 and connect through Session Manager (no SSH keys).

Policies attached:
- AmazonS3ReadOnlyAccess
- AmazonSSMReadOnlyAccess
- AmazonSSMManagedInstanceCore

![IAM role](docs/screenshots/01-iam-role.png)

### S3 Bucket
I created an S3 bucket in `us-east-1` to store the app code and nginx config.
- Block all public access: ON
- Versioning: Disabled
- Encryption: SSE-S3

![S3 bucket](docs/screenshots/02-s3-bucket-with-code.png)

## Network

### VPC
I created a custom VPC named `three-tier-vpc` with CIDR `10.0.0.0/16`.

![VPC](docs/screenshots/03-vpc.png)

### Subnets
I created 6 subnets across 2 Availability Zones, 3 in each:

| Subnet | Tier | AZ | CIDR |
|---|---|---|---|
| Public-Web-Subnet-AZ1 | Web | us-east-1a | 10.0.0.0/24 |
| Public-Web-Subnet-AZ2 | Web | us-east-1b | 10.0.2.0/24 |
| Private-App-Subnet-AZ1 | App | us-east-1a | 10.0.4.0/24 |
| Private-App-Subnet-AZ2 | App | us-east-1b | 10.0.6.0/24 |
| Private-DB-Subnet-AZ1 | Database | us-east-1a | 10.0.8.0/24 |
| Private-DB-Subnet-AZ2 | Database | us-east-1b | 10.0.10.0/24 |

The web subnets are public. The app and database subnets are private.
I enabled auto-assign public IP on the 2 public subnets only.

![Subnets](docs/screenshots/04-subnets.png)

### Internet Gateway
`three-tier-igw` is attached to `three-tier-vpc` and gives the public subnets internet access.

![Internet Gateway](docs/screenshots/05-igw.png)

### NAT Gateways
One NAT gateway per AZ, in the public subnets, so private instances can reach the internet without being exposed.
- `nat-gw-az1` in `Public-Web-Subnet-AZ1`
- `nat-gw-az2` in `Public-Web-Subnet-AZ2`

![NAT gateways](docs/screenshots/06-nat-gateways.png)

### Route Tables

#### Public-RT
Sends internet traffic to the Internet Gateway. Linked to both public subnets.

![Public-RT routes](docs/screenshots/07-public-rt-routes.png)
![Public-RT subnets](docs/screenshots/07-public-rt-associations.png)


#### Private-RT-AZ1
Linked to `Private-App-Subnet-AZ1`. Sends internet traffic to `nat-gw-az1`.

![Private-RT-AZ1 subnets](docs/screenshots/07-private-rt-az1-associations.png)
![Private-RT-AZ1 routes](docs/screenshots/07-private-rt-az1-routes.png)


#### Private-RT-AZ2
Linked to `Private-App-Subnet-AZ2`. Sends internet traffic to `nat-gw-az2`.

![Private-RT-AZ2 subnets](docs/screenshots/07-private-rt-az2-associations.png)
![Private-RT-AZ2 routes](docs/screenshots/07-private-rt-az2-routes.png)

The 2 database subnets use the main route table (local only), so they have no internet access.
It gives the public subnets a path to the internet.

### Network Overview
The VPC resource map shows the full network: 6 subnets across 2 AZs, 4 route tables, the Internet Gateway and 2 NAT gateways.

![VPC resource map](docs/screenshots/08-resource-map.png)

## Step 3: Security Groups

Each tier only accepts traffic from the tier in front of it.

| Security group | Allows | From |
|---|---|---|
| internetfacing-lb-sg | HTTP 80 | Anywhere |
| WebTier-sg | HTTP 80 | internetfacing-lb-sg |
| internal-lb-sg | HTTP 80 | WebTier-sg |
| Privateinstances-sg | TCP 4000 | internal-lb-sg |
| DB-sg | MySQL 3306 | Privateinstances-sg |

![Security groups](docs/screenshots/09-security-groups.png)

## Step 4: Database

### DB Subnet Group
`three-tier-subnet-group` contains the 2 private DB subnets (one per AZ) where Aurora will run.

![DB subnet group](docs/screenshots/11-db-subnet-group.png)
