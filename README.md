# aws-three-tier-architecture
Highly available three-tier web app on AWS (VPC, ALB, EC2 Auto Scaling, RDS MySQL), built via the console

![Architecture](architecture.png)

**Services used:** VPC, EC2, Auto Scaling, Application Load Balancer (internet-facing and internal), RDS MySQL, S3, IAM, NAT Gateway, Systems Manager (Session Manager)

**Credits:** Based on the AWS three-tier web architecture workshop (aws-samples). The application code is from the workshop. I built the infrastructure around it myself.

## Repository Structure
```
aws-three-tier-architecture/
├── README.md
├── architecture.png
├── app/                 (workshop code, credited)
├── config/nginx.conf
└── docs/
    ├── NOTES.md
    └── screenshots/
```

## Step 1: Setup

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

## Step 2: Network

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
`three-tier-subnet-group` contains the 2 private DB subnets (one per AZ) where the database runs.

![DB subnet group](docs/screenshots/11-db-subnet-group.png)

### RDS MySQL Database
`three-tier-db` runs MySQL 8.0 on a `db.t3.micro`, in the private DB subnets, with no public access. Only the app tier can reach it, through `DB-sg`. It is Single-AZ (see Future Improvements).

![RDS database](docs/screenshots/12-rds-database.png)

## Step 5: App Tier

### App Instance
`mywebserver1` runs in the private app subnet (no public IP) with the `ec2-three-tier-access` role.

![App instance](docs/screenshots/13-app-instance.png)

### Database Setup
From the app instance I connected to the database, created `webappdb` and a `transactions` table, and added a test row.

![Database and table](docs/screenshots/14-db-table.png)

### App Test
The app runs with `pm2`. `/health` and `/transaction` both respond, and `/transaction` returns the row from the database.

![App test](docs/screenshots/15-app-test.png)

## Step 6: App Tier Scaling

### AMI
`AppTierImage` is an image of the working app instance, so new instances start with the app already installed.

![App tier AMI](docs/screenshots/16-app-ami.png)

### Internal Load Balancer
`App-Tier-Internal-lb` is an internal load balancer in the 2 private app subnets. It sends traffic to `AppTierTargetGroup` on port 4000.

![Internal load balancer](docs/screenshots/18-internal-lb%20%281%29.png)

### Launch Template
`AppTier-LT` launches `t3.micro` instances from `AppTierImage`, with the `Privateinstances-sg` security group and the `ec2-three-tier-access` role.

![App tier launch template](docs/screenshots/18-app-launch-template.png)

### Auto Scaling Group
`AppTier-ASG` keeps 2 app instances running, one in each private app subnet, and registers them with the internal load balancer.

![App tier Auto Scaling group](docs/screenshots/19-app-asg.png)

### Target Group Health
Both app instances (one per AZ) pass the `/health` check on port 4000.

![App tier target group](docs/screenshots/17-app-target-group.png)

## Step 7: Web Tier

### Web Instance
`Web Tier` runs in the public subnet with a public IP and the `WebTier-sg` security group. It serves the React app through nginx and forwards `/api/` requests to the internal load balancer.

![Web instance](docs/screenshots/20-web-instance.png)

### Web Tier Test
The demo page reads and writes rows in the database through all three tiers.

![Web tier test](docs/screenshots/21-web-tier-test.png)

### nginx Status
nginx is running and enabled, so it starts automatically on every new web instance. The config is in [`config/nginx.conf`](config/nginx.conf).

![nginx status](docs/screenshots/21-nginx.png)

## Step 8: Web Tier Scaling

### AMI
`WebTierImage` is an image of the working web instance.

![Web tier AMI](docs/screenshots/22-web-ami.png)

### Internet-facing Load Balancer
`Web-Tier-External-lb` is the only public entry point. It sits in the 2 public subnets and sends traffic to `WebTierTargetGroup` on port 80.

![Internet-facing load balancer](docs/screenshots/23-internet-lb.png)

### Launch Template
`WebTier-LT` launches `t3.micro` instances from `WebTierImage`, with the `WebTier-sg` security group and the `ec2-three-tier-access` role.

![Web tier launch template](docs/screenshots/24-web-launch-template.png)

### Auto Scaling Group
`WebTier-ASG` keeps 2 web instances running, one in each public subnet, and registers them with the internet-facing load balancer.

![Web tier Auto Scaling groups](docs/screenshots/24-web-asg.png)

### Target Group Health
Both web instances pass the `/health` check on port 80.

![Web tier target group](docs/screenshots/24-web-target-group.png)

## Step 9: Final Test
The site is reached only through the internet-facing load balancer. The DB Demo page reads and writes rows through the web tier, the internal load balancer, the app tier and the database.

![Home page](docs/screenshots/25-final-home.png)
![DB demo page](docs/screenshots/25-final-website.png)

## Problems I Faced

**Aurora MySQL was not available.** The account was on the AWS Free plan, so the Aurora option was greyed out. I used RDS MySQL 8.0 instead. The architecture is the same.

**The app could not log in to MySQL 8.0.** The workshop app is old and does not support the new default login method. I switched the admin user to `mysql_native_password`.

**React build failed on the web instance.** `npm run build` stopped with `Environment key "jest/globals" is unknown`, caused by an old ESLint config. I built without the lint step: `DISABLE_ESLINT_PLUGIN=true npm run build`.

**nginx returned 500 Internal Server Error.** The error log showed `rewrite or internal redirection cycle`. The failed build had left no `index.html` in the `build` folder. After rebuilding, the app loaded.

**Web tier could not reach the app tier.** `/api/transaction` returned `Cannot GET` from the app. nginx was forwarding the `/api/` prefix, but the app only serves `/transaction`. I added a trailing `/` to `proxy_pass` so nginx strips the prefix.

## Cost and Cleanup
NAT gateways, the database, EC2 instances and load balancers are billed while they run. After testing, I deleted everything in this order: Auto Scaling groups, load balancers, target groups, RDS database, NAT gateways and Elastic IPs, AMIs and snapshots, launch templates, DB subnet group, VPC.

## Future Improvements
- Rebuild the same stack with Terraform
- Use Multi-AZ for the database
- Add HTTPS with ACM on the load balancer
- Keep the database password in AWS Secrets Manager instead of a config file
- Add scaling policies to the Auto Scaling groups
- Upgrade the old Node.js 16 and the workshop app dependencies
