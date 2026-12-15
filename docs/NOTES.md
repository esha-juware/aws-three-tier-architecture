# Notes

Short notes for myself and for interviews. No passwords or keys here.

## Design decisions
- 3 tiers in 3 kinds of subnets: public (web), private (app), private (database). Only the web tier is reachable from the internet.
- 2 Availability Zones for the web and app tiers, with an Auto Scaling group of 2 instances in each tier.
- One NAT gateway per AZ, so an AZ failure does not cut off the other AZ's private instances.
- Security groups chain from the front to the back: each tier only accepts traffic from the tier in front of it.
- Database is RDS MySQL 8.0, Single-AZ, private, because Aurora was not available on the Free plan.
- Sessions use Session Manager instead of SSH keys.

## Build order
1. IAM role, S3 bucket (app code and nginx.conf)
2. VPC, subnets, IGW, route tables, NAT gateways
3. Security groups
4. DB subnet group, RDS database
5. App instance, database and table, pm2
6. App AMI, target group, internal load balancer, launch template, Auto Scaling group
7. Web instance, nginx
8. Web AMI, target group, internet-facing load balancer, launch template, Auto Scaling group
9. Test through the load balancer, then delete everything

## Commands I want to remember

Install the MySQL client on Amazon Linux 2023:
```
sudo dnf install mariadb105 -y
mysql -h <db-endpoint> -u admin -p
```

MySQL 8.0 login method for the old workshop app:
```
ALTER USER 'admin'@'%' IDENTIFIED WITH mysql_native_password BY '<password>';
```

Database and table:
```
CREATE DATABASE webappdb;
USE webappdb;
CREATE TABLE IF NOT EXISTS transactions (id INT NOT NULL AUTO_INCREMENT, amount DECIMAL(10,2), description VARCHAR(100), PRIMARY KEY(id));
```

App tier (Node 16 and pm2):
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
source ~/.bashrc
nvm install 16
nvm use 16
npm install -g pm2
aws s3 cp s3://<bucket>/app-tier/ app-tier --recursive
cd ~/app-tier && npm install
pm2 start index.js
pm2 startup      # then run the command it prints
pm2 save
curl http://localhost:4000/health
curl http://localhost:4000/transaction
```

Web tier:
```
aws s3 cp s3://<bucket>/web-tier/ web-tier --recursive
cd ~/web-tier && npm install
DISABLE_ESLINT_PLUGIN=true npm run build
sudo dnf install nginx -y
sudo aws s3 cp s3://<bucket>/nginx.conf /etc/nginx/nginx.conf
sudo systemctl restart nginx
sudo systemctl enable nginx
chmod -R 755 /home/ec2-user
```

Checks:
```
sudo nginx -t
sudo tail -n 5 /var/log/nginx/error.log
curl http://localhost/api/transaction
```

## Errors and fixes
- `Environment key "jest/globals" is unknown` during `npm run build`: build with `DISABLE_ESLINT_PLUGIN=true`.
- nginx 500 with `rewrite or internal redirection cycle`: `build/index.html` was missing, rebuild.
- `Cannot GET /api/transaction` from the app: add a trailing `/` to `proxy_pass` in nginx.conf.
- `Access denied for user 'admin'`: wrong master password, reset it in RDS (Modify).
- Terminal froze during `npm run build` or `dnf install` on a `t3.micro`: reboot the instance and run the step again.

## Cleanup order
Auto Scaling groups, load balancers, target groups, RDS database, NAT gateways and Elastic IPs, AMIs and snapshots, launch templates, DB subnet group, VPC.
