# Gorgeous Cupcakes — ICTCLD505 Assessment Task 2, Part 2.4

Prepared by Bojie Qiao.

## 1. What the package contains

Gorgeous Cupcakes is a PHP and MySQL web application. Users can sign in, browse products, add or update products, and upload a product image. This package contains adapted CloudFormation templates and application files for the AWS Academy Learner Lab in N. Virginia (`us-east-1`).

The Part 2 deployment verified in the lab runs Apache and PHP on Amazon Linux 2023 EC2, with MySQL 8.4.13 in private Amazon RDS. The tested site uses HTTPS and a self-signed lab certificate. Section 4 provides a Docker procedure for running the PHP web tier in a container on the same EC2 instance. It reuses private RDS and can run alongside the verified HTTPS site. The Docker procedure is prepared for a separate runtime test. Part 3 covers the original multi-tier orchestration templates.

| File | Purpose |
|---|---|
| `cloud_form_vpc.yaml` | Creates the VPC, one public subnet, two private subnets, routes and security groups. |
| `cloud_form_rds_part2.yaml` | Provisions the private MySQL instance. The template imports the private subnet and database security group IDs. |
| `cloud_form_ec2_part2.yaml` | Provisions the EC2 web server. The startup script installs Apache, PHP and a MySQL client. |
| `gorgeous_cupcakes_v1.sql` | Supplied schema and sample data. |
| `gorgeous_cupcakes_part2.zip` | Application files with the PHP connection adapted to read a private RDS configuration file. |
| `setup_gorgeous_cupcakes_part2.sh` | Installs the application directly on EC2 and sets up the HTTPS staging site. |
| `cloud_form_vpc_tag_update.yaml`, `cloud_form_vpc_delete_demo.yaml` | Templates used to demonstrate an update and deletion of a temporary resource. |
| `container/`, `run_gorgeous_cupcakes_container.sh` | Docker image definition, Apache settings, and script to build, start and check the container. |

## 2. Prepare the AWS environment

Use an active AWS Academy Learner Lab session, access to CloudFormation in `us-east-1`, the `vockey` EC2 private key, and your current public IPv4 address. Supply your own RDS administrator and application database passwords. The administrator password for this template must contain 16–41 letters and digits. The web installer accepts an application database password of 24–40 letters and digits. Keep both passwords and the SSH private key outside the package and screenshot repository.

On a fresh lab, use **CloudFormation → Create stack** and upload the files in this order. Wait for each stack to show `CREATE_COMPLETE`. If your stacks already exist and the website works, skip to section 3 or 4.

| Order | Stack name | Select this file | Key parameters |
|---|---|---|---|
| 1 | `ICTCLD505-P2-VPC` | `cloud_form_vpc.yaml` | Set `CFSSHIP` to your public IPv4 address followed by `/32`. Keep the lab subnet defaults. |
| 2 | `ICTCLD505-P2-RDS` | `cloud_form_rds_part2.yaml` | Set `CFVpcStackName` to `ICTCLD505-P2-VPC` and `CFDatabaseEngineVersion` to `8.4.13` if available for `db.t4g.micro`. Enter the administrator password in `CFDatabasePassword`. |
| 3 | `ICTCLD505-P2-Web` | `cloud_form_ec2_part2.yaml` | Set `CFVpcStackName` to `ICTCLD505-P2-VPC`. Confirm the EC2 key pair and instance type match the lab. |

Open the Web stack’s **Outputs** and record `WebPublicIPv4` and `WebHealthUrl`. Load `WebHealthUrl` and look for **Apache and PHP are ready**. Copy `DatabaseEndpoint` from the RDS stack’s **Outputs**.

### 2.1 Initialise the database and install the site

For a new deployment, copy `gorgeous_cupcakes_part2.zip`, `gorgeous_cupcakes_v1.sql` and `setup_gorgeous_cupcakes_part2.sh` to the EC2 user’s home directory using SCP or SFTP. Connect to EC2 as `ec2-user` with the Learner Lab key. Run the remaining commands in that EC2 SSH session. Replace `RDS_ENDPOINT` and `EC2_PUBLIC_IP` in the examples with the values from the stack outputs. Keep the RDS endpoint as a hostname without a URL scheme or port.

```bash
curl -fsSL https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem -o "$HOME/rds-ca.pem"
```

This downloads the AWS RDS certificate bundle, which the database client uses to verify the server. It normally returns silently.

```bash
mariadb --host=RDS_ENDPOINT --user=admin --password \
  --ssl-ca="$HOME/rds-ca.pem" --ssl-verify-server-cert \
  < "$HOME/gorgeous_cupcakes_v1.sql"
```

This imports the schema and sample data into a fresh RDS instance. Enter the database administrator password when prompted. The SQL creates the `gorgeous_cupcakes` database, and the import normally returns to the prompt without a success message. Use this import for a fresh database.

```bash
MYSQL_HISTFILE=/dev/null mariadb --host=RDS_ENDPOINT --user=admin --password \
  --ssl-ca="$HOME/rds-ca.pem" --ssl-verify-server-cert
```

This opens the MySQL prompt over a verified TLS connection so you can create the application account. The session disables local SQL history to avoid storing the password you enter in the next step. Enter the administrator password. Expect a prompt beginning with `MySQL` or `MariaDB`.

```sql
CREATE USER 'cupcakes_app'@'EC2_PRIVATE_IP' IDENTIFIED BY 'APP_PASSWORD' REQUIRE SSL;
```

Replace `EC2_PRIVATE_IP` with the web instance’s **Private IPv4 address** and `APP_PASSWORD` with your application database password. This creates a login restricted to the web instance and requires TLS. Expect `Query OK`.

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON gorgeous_cupcakes.* TO 'cupcakes_app'@'EC2_PRIVATE_IP';
```

This grants only the data access the app needs within the `gorgeous_cupcakes` database. Use the same private IP as before. Expect `Query OK`.

```sql
EXIT;
```

This closes the database client and returns to the EC2 shell prompt.

```bash
bash "$HOME/setup_gorgeous_cupcakes_part2.sh" RDS_ENDPOINT EC2_PUBLIC_IP
```

This verifies the application database login, installs the web files and configures Apache HTTPS. At the hidden prompt, enter the application database password. For a fresh install, expect a product count of 10, Apache `Syntax OK`, and a successful HTTPS login page check. The installer stores the app settings outside the web directory and limits website access to the IP used for SSH.

## 3. Use and verify the HTTPS staging site

1. From the computer used to connect over SSH, open `https://EC2_PUBLIC_IP/`. The login page should appear. The browser can show a trust warning for the self-signed lab certificate. Compare the displayed certificate fingerprint with the fingerprint printed by the installer before trusting it for this lab.
2. Sign in with a test website account, or use **Sign up** to create one. A website account is separate from the RDS accounts.
3. Open **View All Products** and check that the sample products appear. To check writes on the deployed site, add a test cupcake with a JPG or PNG under 500 KB, then refresh the product list and check the image and product details.
4. If the lab restarts EC2, recheck its public IPv4 address. Update the HTTPS configuration and certificate if it changes. The web app’s RDS account is tied to the EC2 private IPv4 address.

## 4. Run the containerised web application

Use the configured EC2 instance from sections 2–3. The Docker run reuses its private RDS endpoint and application credentials. The script copies the database settings and trust bundle out of the existing server configuration and mounts the copy read-only into the container. The build context contains application code and Apache settings. Docker publishes the preview on EC2 loopback port `8080`, and the website on port `443` stays available.

1. Upload `ICTCLD505_Part2_Deployment_Package.zip` to the EC2 home directory using the same SCP or SFTP connection as before. From the EC2 SSH session, run:

```bash
unzip -q "$HOME/ICTCLD505_Part2_Deployment_Package.zip" -d "$HOME/ictcld505-part2"
```

This extracts the package into its own folder. Expect no output on a fresh extraction.

```bash
bash "$HOME/ictcld505-part2/run_gorgeous_cupcakes_container.sh"
```

This installs and starts Docker if needed, builds the Apache/PHP image, mounts the private database settings, and starts the web container. It creates the `gorgeous-cupcakes-p2-uploads` volume for images and tests the login page against RDS. Expect `gorgeous-cupcakes-p2` with status `Up`, a mapping of `127.0.0.1:8080->80/tcp`, and **Container login page verified with the private RDS connection.**

2. To open the preview in a browser, run this in a separate Windows PowerShell window. Replace `EC2_PUBLIC_IP` with the public address from the Web stack. Adjust the key path if yours is different.

```powershell
ssh -N -L 8080:127.0.0.1:8080 -i "$env:USERPROFILE\Downloads\labsuser.pem" ec2-user@EC2_PUBLIC_IP
```

This forwards local port 8080 to the EC2 container preview over encrypted SSH. Expect the terminal to remain open without returning a prompt. Keep it open and visit `http://127.0.0.1:8080/`. Sign in and view the seeded products to verify the preview. The preview shares product records with the HTTPS site and has a separate upload volume. Use the HTTPS site for the existing uploaded-image demonstration.

3. To stop the preview, return to the EC2 SSH session and run:

```bash
sudo docker stop gorgeous-cupcakes-p2
```

This stops the container and prints its name. The upload volume remains available. Rerun the container script to start the preview again. Close the separate SSH tunnel with **Ctrl+C** when finished.

## 5. Troubleshooting and handover

| Symptom | Check and resolution |
|---|---|
| RDS rejects MySQL `8.0.42`. | Check which MySQL versions AWS offers for the selected region and instance class. This lab deployed `8.4.13`. |
| Apache reports a missing `localhost.crt`. | Use the corrected installer. It points the default Apache SSL configuration at the generated certificate and key. |
| Docker preview returns an error. | Check the container status and logs. Confirm the existing host configuration files are present and the RDS app account allows the current EC2 private IP. |

```bash
sudo docker logs --tail 40 gorgeous-cupcakes-p2
```

This shows the most recent container messages. For a healthy request, look for the login page request returning HTTP 200. A PHP database message indicates that the configuration or RDS connection needs checking.

Keep the lab ready for the assessor’s demonstration. After assessment and any required backup, remove the dependent Web and RDS stacks before the VPC stack. Review any retained RDS snapshots before closing out resources.
