# ICTCLD505 AT2 Part 2.5 demonstration instruction book

**Project:** Gorgeous Cupcakes on AWS Academy Learner Lab  
**Student:** Bojie Qiao  
**Region:** N. Virginia (`us-east-1`)

This book reconstructs the Part 2 lab work from the project files, screenshots and command transcript. It also gives the order for presenting the work to Elan. Where a screenshot showed only the result, the book provides an equivalent command or a console path. Values that change between lab sessions, such as IP addresses, use placeholders or prompts. Passwords are entered at prompts.

The EC2 and RDS deployment, HTTPS website, product and image test, VPC tag update, temporary security group deletion and Apache stop/start were completed in the lab. The **Part 2.5 demonstration and Elan’s sign-off are pending**. The Part 2.4 README also documents a Docker preview that still needs a runtime test.

## Contents

1. [Choose the demonstration path](#1-decide-what-to-run-on-the-day)
2. [Prepare the files and AWS session](#2-prepare-the-files-and-aws-session)
3. [Validate and deploy the VPC](#3-validate-and-deploy-the-vpc)
4. [Check MySQL and deploy RDS](#4-check-mysql-availability-and-deploy-private-rds)
5. [Deploy EC2 and verify PHP](#5-deploy-the-ec2-web-server-and-verify-php)
6. [Copy the application files](#6-copy-the-sql-application-and-installer-to-ec2)
7. [Import the database and install the website](#7-import-the-database-and-install-the-website)
8. [Test the application in the browser](#8-prove-the-application-works-in-the-browser)
9. [Show the update, deletion and service evidence](#9-show-the-part-22-update-deletion-and-service-evidence)
10. [Present Part 2.5 and obtain sign-off](#10-present-part-25-and-obtain-sign-off)

## 1. Decide what to run on the day

| If Elan asks for… | Use this sequence |
|---|---|
| A fresh deployment | Start in the intended fresh lab environment. Follow Sections 2–8. Then demonstrate the running app and cover the evidence in Sections 9–10. Use the new stack outputs throughout. |
| A demonstration using the running environment | Use Section 2 to confirm access and use the read-only checks in Sections 3–5 to show the three stacks. Use Section 8 to prove the application works. If Elan wants a live CloudFormation update, use the tag or temporary resource demonstration in Section 9. |
| Both Part 2.5 and Part 3.10 in one meeting | Present the Part 2 solution using this book. Present the separately prepared Part 3 solution and obtain sign-off for both parts. |

The original lab order was **VPC → RDS → EC2 → SQL import → application setup → HTTPS and product test**. The VPC comes first because both other stacks import its network IDs. The app needs both the EC2 web runtime and the populated RDS database.

| Where | What you do there |
|---|---|
| **AWS CloudShell** | Run the AWS CLI commands for CloudFormation, EC2 availability and RDS. The prompt is typically `~ $`. |
| **Windows PowerShell** | Use `scp` to copy files and `ssh` to connect from your PC. The prompt begins with `PS C:\...>`. |
| **EC2 SSH session** | Run Linux, MariaDB and Apache commands on the web server. The prompt contains `ec2-user@ip-...`. |
| **Web browser** | Use the AWS console, open the health page and test the HTTPS website. |

## 2. Prepare the files and AWS session

1. Start the Learner Lab. Open the AWS console and select **N. Virginia**.
2. Open CloudShell. Use **Actions → Upload file** to put the three working templates in the CloudShell home directory. Upload the two VPC demonstration variants as well if you will use Section 9.
3. On Windows, keep the adapted app ZIP, installer, supplied SQL, test JPEG and Learner Lab key handy. The command examples use `$env:USERPROFILE\Downloads\labsuser.pem`.
4. From the computer and network you will use for the demonstration, find your current public IPv4 address. We used the AWS [public IP check](https://checkip.amazonaws.com/). Append `/32` when you enter it into the VPC deployment.
5. Open the portfolio to **Part 2.5 — Pre-Defined Template Sign-off**. Have the working files open beside the [original YAML walkthrough](https://chatgpt.com/library?file_id=libfile_7c5e061200688191bf5b749a9325a163&account_id=personal) so you can explain the changes.

| File | Source in the project |
|---|---|
| `cloud_form_vpc.yaml`, `cloud_form_rds_part2.yaml`, `cloud_form_ec2_part2.yaml` | `Part2`. Use these working templates for deployment. |
| `cloud_form_vpc_tag_update.yaml`, `cloud_form_vpc_delete_demo.yaml` | `Part2`. Used for the update and temporary security group demonstration. |
| `gorgeous_cupcakes_part2.zip`, `setup_gorgeous_cupcakes_part2.sh`, `strawberry-vanilla-cupcake.jpg` | `Part2`. The application ZIP and installer also come in the deployment package. |
| `gorgeous_cupcakes_v1.sql` | `ICTCLD505_AT2_Files\gorgeous_cupcakes-main` and the deployment package. |
| `README.md` | Root of the [Part 2 deployment package](https://chatgpt.com/library?file_id=libfile_2a52c1603a38819199a032ec00d50301&account_id=personal). Part 2.4 documentation and Docker preview instructions. |

**CloudShell — confirm the active lab identity.**

~~~bash
aws sts get-caller-identity --region us-east-1 --output table --no-cli-pager
~~~

This displays the AWS account and assumed role attached to your CloudShell session. Check that they correspond to your Learner Lab before creating resources. Expect a table containing `Account`, `Arn` and `UserId`. Keep account or role details out of any public screenshot.

**CloudShell — check the region’s Availability Zones.**

~~~bash
aws ec2 describe-availability-zones \
  --region us-east-1 \
  --query "AvailabilityZones[?State=='available'].ZoneName" \
  --output table \
  --no-cli-pager
~~~

This lists the available zones in N. Virginia. The VPC template selects two zones for its private subnets. Expect at least two entries. The lab screenshot showed `us-east-1a` through `us-east-1f`.

## 3. Validate and deploy the VPC

**CloudShell — validate the working VPC template.**

~~~bash
aws cloudformation validate-template \
  --template-body file://cloud_form_vpc.yaml \
  --region us-east-1 \
  --no-cli-pager
~~~

This sends the local template to CloudFormation for validation. Expect its description and parameters, including `CFSSHIP` and the VPC and subnet CIDRs. This check catches template syntax problems before deployment. The actual stack creation and service checks verify the AWS resources.

**CloudShell — capture the administrator source address.**

~~~bash
read -rp "Enter your computer's public IPv4 followed by /32: " ADMIN_CIDR
~~~

`read` waits for your input. `-r` reads it literally and `-p` displays the prompt. Type your current public IPv4 followed by `/32` and press Enter. The shell stores it in `ADMIN_CIDR` for the next command. `/32` makes the SSH rule match one IPv4 address.

**CloudShell — create the network stack.**

~~~bash
aws cloudformation deploy \
  --template-file cloud_form_vpc.yaml \
  --stack-name ICTCLD505-P2-VPC \
  --parameter-overrides CFSSHIP="$ADMIN_CIDR" \
  --region us-east-1 \
  --no-cli-pager
~~~

This deploys the working template under the stated stack name and supplies your SSH source range. The template creates the `10.0.0.0/16` VPC, the public and private subnets, the gateway and public route, and the web and database security groups. Expect a success message when the change set finishes.

**CloudShell — verify the VPC stack and exports.**

~~~bash
aws cloudformation describe-stacks \
  --stack-name ICTCLD505-P2-VPC \
  --region us-east-1 \
  --query 'Stacks[0].{Stack:StackName,Status:StackStatus,Exports:Outputs[].{Name:ExportName,Value:OutputValue}}' \
  --output table \
  --no-cli-pager
~~~

This reads the stack state and lists export names and IDs. Expect `CREATE_COMPLETE` after the first deployment or `UPDATE_COMPLETE` after a successful update. Look for the public subnet, both private subnets, and both security group exports.

**Demo explanation.** The web server receives public traffic on ports 80 and 443. SSH on port 22 is restricted to the supplied address range. The RDS security group allows port 3306 from the web server’s group. For example, an RDS import ending in `-CFPrivateSubnet` retrieves the subnet ID that this stack created.

## 4. Check MySQL availability and deploy private RDS

**CloudShell — reproduce the check we used for Elan’s original engine version.**

~~~bash
aws rds describe-orderable-db-instance-options \
  --engine mysql \
  --engine-version 8.0.42 \
  --db-instance-class db.t4g.micro \
  --region us-east-1 \
  --query 'OrderableDBInstanceOptions[].{Version:EngineVersion,Class:DBInstanceClass,Storage:StorageType,MinGiB:MinStorageSize}' \
  --output table \
  --no-cli-pager
~~~

This is a read-only query for supported combinations. During our lab it returned `InvalidParameterCombination` and `Cannot find version 8.0.42 for mysql`. The command did not create a database. For the demonstration, you can show the recorded error and run the options query below if the list needs to be checked again.

**CloudShell — find supported MySQL 8.4 options.**

~~~bash
aws rds describe-orderable-db-instance-options \
  --engine mysql \
  --db-instance-class db.t4g.micro \
  --region us-east-1 \
  --query "OrderableDBInstanceOptions[?starts_with(EngineVersion, '8.4.') && StorageType=='gp3'].{Version:EngineVersion,Class:DBInstanceClass,MinGiB:MinStorageSize}" \
  --output table \
  --no-cli-pager
~~~

This lists MySQL 8.4 releases offered for `db.t4g.micro` with `gp3` storage, plus the minimum storage. We found `8.4.13` with a 20 GiB minimum. For a fresh deployment, use the value shown as available in your lab. The commands below show the version we successfully deployed.

**CloudShell — read the RDS administrator password.**

~~~bash
read -rsp "Enter a new RDS administrator password: " RDS_ADMIN_PASSWORD
~~~

`-s` hides what you type. Enter a unique password with **16–41 letters or digits** for the working template and keep it available for the import. The prompt may share a line with the next shell prompt because `read -s` does not print a newline. In the first attempt, CloudFormation rejected a password that did not match the alphanumeric rule.

**CloudShell — create the database stack.**

~~~bash
aws cloudformation deploy \
  --template-file cloud_form_rds_part2.yaml \
  --stack-name ICTCLD505-P2-RDS \
  --parameter-overrides \
    CFVpcStackName=ICTCLD505-P2-VPC \
    CFDatabaseEngineVersion=8.4.13 \
    CFDatabasePassword="$RDS_ADMIN_PASSWORD" \
  --region us-east-1 \
  --no-cli-pager
~~~

This uses the VPC exports to place the database on the private network. It sends the version and password to the working template. The template uses identifier `ictcld505p2mysql`, `db.t4g.micro`, 20 GiB of `gp3` storage, Single-AZ and public access disabled. Expect CloudFormation to report a successful deployment after RDS finishes provisioning. If CloudShell reconnects, check the stack before retrying.

**CloudShell — verify CloudFormation’s result.**

~~~bash
aws cloudformation describe-stacks \
  --stack-name ICTCLD505-P2-RDS \
  --region us-east-1 \
  --query 'Stacks[0].{Stack:StackName,Status:StackStatus,Reason:StackStatusReason}' \
  --output table \
  --no-cli-pager
~~~

This reads the existing stack and any reported reason. In the lab, it showed `CREATE_COMPLETE` and no failure reason. If it shows an in-progress state, open the stack’s **Events** tab to see what it is doing.

**CloudShell — verify the running DB instance and obtain its endpoint.**

~~~bash
aws rds describe-db-instances \
  --db-instance-identifier ictcld505p2mysql \
  --region us-east-1 \
  --query 'DBInstances[0].{Status:DBInstanceStatus,Version:EngineVersion,Public:PubliclyAccessible,Endpoint:Endpoint.Address}' \
  --output table \
  --no-cli-pager
~~~

This checks the RDS service directly. We saw `available`, `8.4.13` and `Public: False`. Copy the `Endpoint` hostname for the EC2 steps. You can get the same hostname from **CloudFormation → ICTCLD505-P2-RDS → Outputs → DatabaseEndpoint**. The hostname is what the database client and PHP use to find RDS.

**Demo explanation.** RDS was running here, but it still needed the cupcake schema and sample data. RDS creates the database service. Our SQL import creates the app’s tables and data.

## 5. Deploy the EC2 web server and verify PHP

**CloudShell — validate the working EC2 template.**

~~~bash
aws cloudformation validate-template \
  --template-body file://cloud_form_ec2_part2.yaml \
  --region us-east-1 \
  --query 'Parameters[].ParameterKey' \
  --output table \
  --no-cli-pager
~~~

This checks the YAML and shows the parameter names. Expect `CFVpcStackName`, `CFWebKeyName`, `CFWebInstanceType` and `CFWebAmi`. These inputs make the template easier to deploy in the lab than the original file with fixed subnet, security group and image IDs.

**CloudShell — deploy the web stack.**

~~~bash
aws cloudformation deploy \
  --template-file cloud_form_ec2_part2.yaml \
  --stack-name ICTCLD505-P2-Web \
  --parameter-overrides CFVpcStackName=ICTCLD505-P2-VPC \
  --region us-east-1 \
  --no-cli-pager
~~~

This launches an Amazon Linux 2023 `t3.micro` instance with the default lab key `vockey`. The template imports the public subnet and web security group. On first launch its `UserData` installs Apache, PHP, PHP-FPM, MySQL support for PHP and the MariaDB command-line client. Expect the stack deployment success message.

**CloudShell — find the web outputs.**

~~~bash
aws cloudformation describe-stacks \
  --stack-name ICTCLD505-P2-Web \
  --region us-east-1 \
  --query 'Stacks[0].{Status:StackStatus,Outputs:Outputs[].{Name:OutputKey,Value:OutputValue}}' \
  --output table \
  --no-cli-pager
~~~

This displays the stack status and web instance outputs. Expect `CREATE_COMPLETE` and the `WebHealthUrl`, `WebPublicIPv4` and `WebInstanceId` values. Record the public IP. In the EC2 console, select the instance using `WebInstanceId` and record its **Private IPv4 address** for the database account setup.

**Browser — open `WebHealthUrl`.** The expected text is **Apache and PHP are ready**. It proves the instance can answer an HTTP request and Apache can execute PHP. For the end-to-end test, continue to the app login and product list in Section 8.

## 6. Copy the SQL, application and installer to EC2

Run these commands on **Windows PowerShell**, from the root of your project folder.

~~~powershell
$LabKey = "$env:USERPROFILE\Downloads\labsuser.pem"
~~~

This sets the path to the Learner Lab SSH private key for the later SCP and SSH commands. Change the filename here if your key is stored elsewhere.

~~~powershell
$WebPublicIPv4 = Read-Host "Enter WebPublicIPv4 from the CloudFormation Web stack"
~~~

This prompts for the web server’s public IPv4 and stores it in a PowerShell variable. Type just the address from the current stack output.

~~~powershell
scp -i "$LabKey" ".\ICTCLD505_AT2_Files\gorgeous_cupcakes-main\gorgeous_cupcakes_v1.sql" "ec2-user@${WebPublicIPv4}:~/"
~~~

`scp` copies the SQL file through SSH. `-i` selects the private key, `ec2-user` is the Amazon Linux login, and `~/` puts the file in that user’s home directory on EC2. The braces separate the IP variable from the colon in the SCP destination. If SSH shows a first-connection host fingerprint prompt, check it against the instance’s fingerprint before accepting. Expect the filename and `100%` after a successful copy.

### If Windows OpenSSH reports bad permissions

Our first copy failed because the key inherited access for another Windows group. OpenSSH ignored the key. These are the two access-control changes we made, expressed using the current Windows account.

~~~powershell
icacls.exe "$LabKey" /grant:r "$($env:USERDOMAIN)\$($env:USERNAME):(F)"
~~~

This grants your Windows account direct full control of the key file. `/grant:r` replaces earlier explicit grants for that account. PowerShell expands the domain and username inside the two `$()` expressions. `(F)` means full control. Expect one file processed successfully. This direct grant keeps your account able to read the key after the next command.

~~~powershell
icacls.exe "$LabKey" /inheritance:r
~~~

This removes inherited permission entries from the key file. It addresses the inherited group access OpenSSH reported in our lab. Expect one file processed successfully. Retry the SCP command above. Our retry showed `100%`.

**Windows PowerShell — upload the adapted web app and corrected installer.**

~~~powershell
scp -i "$LabKey" ".\Part2\gorgeous_cupcakes_part2.zip" ".\Part2\setup_gorgeous_cupcakes_part2.sh" "ec2-user@${WebPublicIPv4}:~/"
~~~

This copies the application archive and installer to the EC2 home directory. Expect both filenames and `100%`. If you are using the deployment ZIP, point the source paths to the extracted copies.

**Windows PowerShell — open the SSH session.**

~~~powershell
ssh -i "$LabKey" "ec2-user@$WebPublicIPv4"
~~~

This connects to the EC2 instance. Expect an Amazon Linux 2023 banner and a prompt containing `ec2-user@ip-…`. Run the commands in Section 7 inside that SSH session.

## 7. Import the database and install the website

### 7.1 Save the endpoint and download the RDS trust bundle

~~~bash
read -rp "Paste the RDS endpoint hostname: " RDS_ENDPOINT
~~~

Run this **on EC2**. Paste the hostname shown as `DatabaseEndpoint` in CloudFormation or `Endpoint` in the RDS check. Enter only the hostname. Bash stores it for the database commands in this shell. Repeat the prompt if you open a new SSH session.

~~~bash
curl -fsSL https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem -o "$HOME/rds-ca.pem"
~~~

This downloads the RDS certificate authority bundle into the EC2 user’s home directory. `-f` treats an HTTP error as failure, `-sS` keeps successful output quiet and shows errors, `-L` follows redirects, and `-o` saves to the given file. Expect a return to the prompt without output. The MariaDB client uses this bundle to verify the RDS server’s certificate.

### 7.2 Import and verify the supplied SQL

Use the import on a **fresh** application database. The supplied SQL inserts seeded rows with fixed IDs. For the already configured demonstration site, go straight to the verification query.

~~~bash
mariadb --host="$RDS_ENDPOINT" --user=admin --password \
  --ssl-ca="$HOME/rds-ca.pem" --ssl-verify-server-cert \
  < "$HOME/gorgeous_cupcakes_v1.sql"
~~~

`mariadb` is the database client. `--host` selects RDS, `--user=admin` selects the database administrator, and `--password` prompts for the administrator’s password. The TLS options use the trust bundle and verify the server. `<` sends the SQL file into the client. A successful import normally returns quietly. Our first attempt reported `ERROR 1045`. Retrying with the correct administrator password succeeded.

~~~bash
mariadb --host="$RDS_ENDPOINT" --user=admin --password \
  --ssl-ca="$HOME/rds-ca.pem" --ssl-verify-server-cert \
  --database=gorgeous_cupcakes \
  --execute="SHOW TABLES; SELECT COUNT(*) AS ProductCount FROM product;"
~~~

This connects over verified TLS and selects `gorgeous_cupcakes`. `SHOW TABLES` lists the tables. `SELECT COUNT(*)` counts the product rows and labels the result `ProductCount`. We saw `category`, `product` and `user`, plus **10 products** after import. An existing database may show a different count after you add test records.

### 7.3 Create and verify the application database account

Do this once for a fresh database and EC2 private IP. The live working lab already has the account and grants. Use the **private** IPv4 of the EC2 **Web** instance because RDS receives the connection through the VPC.

~~~bash
read -rp "Enter the EC2 private IPv4 from the EC2 console: " EC2_PRIVATE_IP
~~~

This stores the address for the host part of the MySQL account. Our original lab used `10.0.0.140`. Use the current address if you rebuilt the web instance.

~~~bash
IFS= read -rsp "Enter a new app database password (24–40 letters and digits): " CUPCAKES_DB_PASSWORD
~~~

This reads the app password without showing it. `IFS=` preserves the text you enter, `-r` reads it literally, and `-s` keeps it hidden. Press Enter and wait for the shell prompt before pasting the next block. In the lab, pasting too early inserted terminal control characters and caused a Bash syntax error.

~~~bash
if [[ "$CUPCAKES_DB_PASSWORD" =~ ^[A-Za-z0-9]{24,40}$ ]]; then
  mariadb --host="$RDS_ENDPOINT" --user=admin --password \
    --ssl-ca="$HOME/rds-ca.pem" --ssl-verify-server-cert <<SQL
CREATE USER 'cupcakes_app'@'$EC2_PRIVATE_IP' IDENTIFIED BY '$CUPCAKES_DB_PASSWORD' REQUIRE SSL;
GRANT SELECT, INSERT, UPDATE, DELETE ON gorgeous_cupcakes.* TO 'cupcakes_app'@'$EC2_PRIVATE_IP';
SHOW GRANTS FOR 'cupcakes_app'@'$EC2_PRIVATE_IP';
SQL
else
  printf '%s\n' 'Enter an app password with 24–40 letters and digits, then rerun this block.'
fi
~~~

- `if [[ ... =~ ... ]]` checks the app password before inserting it into the SQL text. The pattern permits only the stated letters, digits and length.
- `mariadb ... <<SQL` connects as the RDS administrator over verified TLS and sends the following lines as SQL. At the MariaDB prompt, enter the **RDS administrator password**. The variable in `CREATE USER` already holds the **application password**.
- `CREATE USER` creates `cupcakes_app` for connections from the EC2 private IPv4. `REQUIRE SSL` requires an encrypted MySQL connection.
- `GRANT SELECT, INSERT, UPDATE, DELETE` gives the app the data permissions it needs on `gorgeous_cupcakes`.
- `SHOW GRANTS` displays the permissions. Our successful run showed `GRANT USAGE` and the four database privileges.
- `SQL` ends the input block. `else` and `printf` display the password rule if the format check fails. `fi` closes the conditional.

The first attempt had a paste error and a rejected administrator login. The clean retry produced the grants shown in the transcript. A clean prompt before pasting each block makes it easier to see which program is waiting for input.

### 7.4 Run the installer

~~~bash
read -rp "Enter the Web stack's public IPv4 address: " EC2_PUBLIC_IP
~~~

This stores the web server’s **public** IP for Apache’s site certificate and HTTPS check. Use `WebPublicIPv4` from the Web stack. The MySQL host restriction uses the private address from the previous section.

~~~bash
bash -n "$HOME/setup_gorgeous_cupcakes_part2.sh" && \
  bash "$HOME/setup_gorgeous_cupcakes_part2.sh" "$RDS_ENDPOINT" "$EC2_PUBLIC_IP"
~~~

`bash -n` checks the installer’s shell syntax and normally returns silently. `&&` runs the next command only after that check succeeds. The second `bash` runs the installer using the RDS hostname and EC2 public IP. At the hidden `cupcakes_app` prompt, enter the **application database password** created in Section 7.3.

The installer checks the PHP connection file syntax, verifies the application database account with a product count query and puts the site in `/var/www/gorgeous-cupcakes`. It stores the RDS settings and trust bundle under `/etc/gorgeous-cupcakes`, outside the website directory. It gives Apache write access to the image upload directory and configures a TLS certificate for the EC2 public IP. It tests Apache, reloads the service and checks the HTTPS login page.

**Expected result.** A fresh database returns `ProductCount 10`. The corrected installer then shows `Syntax OK` and `HTTPS login page verified with a working RDS connection.` It prints the URL and certificate fingerprint.

### 7.5 What we fixed when HTTPS setup failed

The first installer run returned 10 products, then reported `AH00526` because `/etc/httpd/conf.d/ssl.conf` pointed to the missing `/etc/pki/tls/certs/localhost.crt`. The corrected installer points the default SSL configuration to the generated certificate and key and tests Apache before reloading. Use the corrected copy from `Part2` or the deployment ZIP.

**EC2 SSH — repeat the configuration check if asked.**

~~~bash
sudo apachectl configtest
~~~

This checks Apache’s configuration and referenced files. Expect `Syntax OK`. A certificate path error here identifies an Apache configuration problem even when the SQL query works.

~~~bash
sudo systemctl reload httpd
~~~

This reloads the checked configuration into the running Apache service. It normally returns silently. Open the HTTPS site afterwards to check that Apache serves the page.

## 8. Prove the application works in the browser

1. From the same PC and network used to connect over SSH and install the site, open `https://EC2_PUBLIC_IP/` using the current EC2 public IPv4. The staging Apache configuration allows the client IPv4 observed during setup. Recheck access if you are presenting from a different network.
2. If the browser shows a trust warning, compare the certificate fingerprint with the installer output. The lab certificate is self-signed. The browser certificate and the AWS RDS trust bundle verify separate connections.
3. Sign in with a **website test account**, or use **Sign up** to create one. The website account is separate from RDS `admin` and `cupcakes_app`.
4. Open **View All Products** and show the seeded products and categories. This demonstrates PHP reading from RDS.
5. For our test, we used **AT2 Test Cupcake – Strawberry Vanilla**, category **Sweet**, with `strawberry-vanilla-cupcake.jpg`. The screenshot after the update showed **A golden vanilla cupcake topped with strawberry buttercream.** and **$4.50 each**.
6. On a fresh database, add the test product and attach the JPEG. On the existing site, use **Update** on the same item and save a small edit if Elan wants to see a write. Use an image under 500 KB.
7. Show the success message. Refresh the product list and confirm the new value persists and the image loads. MySQL stores the product fields and image filename. EC2 serves the image file.

**What to say.** “The stack status shows AWS created the resources. This browser test shows the application can log in, read from MySQL, save a product change and display the uploaded image.”

## 9. Show the Part 2.2 update, deletion and service evidence

We performed all three demonstrations in the lab. For Part 2.5, use the existing screenshots to explain what happened, or repeat the relevant action if Elan asks for it live.

### 9.1 Update the VPC's Name tag

Our original VPC tag was `CFvpc`. The file `cloud_form_vpc_tag_update.yaml` changes the VPC's `Name` tag to `ICTCLD505-P2-VPC`.

**CloudShell — deploy the tag update to the existing VPC stack.**

~~~bash
aws cloudformation deploy \
  --template-file cloud_form_vpc_tag_update.yaml \
  --stack-name ICTCLD505-P2-VPC \
  --region us-east-1 \
  --no-cli-pager
~~~

This compares the new YAML with the existing stack and applies the tag change. For an update, the existing parameter values are reused when omitted. Our run reported a successful update. If your stack already has the same tag and template, CloudFormation may report no changes. To present that case, show the original update event, or use a copy of the template with a new lab tag value if you need to demonstrate a live change.

~~~bash
aws cloudformation describe-stacks \
  --stack-name ICTCLD505-P2-VPC \
  --region us-east-1 \
  --query 'Stacks[0].{Stack:StackName,Status:StackStatus}' \
  --output table \
  --no-cli-pager
~~~

This checks the existing network stack’s status. Our successful tag update returned `UPDATE_COMPLETE`. Open the VPC resource in the AWS console and check its **Name** tag for the visible result.

### 9.2 Create and remove the temporary security group

**CloudShell — add the temporary resource.**

~~~bash
aws cloudformation deploy \
  --template-file cloud_form_vpc_delete_demo.yaml \
  --stack-name ICTCLD505-P2-VPC \
  --region us-east-1 \
  --no-cli-pager
~~~

This updates the existing VPC stack to add `CFDeleteDemoSecurityGroup`. The temporary group is unattached. Expect a successful stack update and `CREATE_COMPLETE` for that resource in the events.

**CloudShell — remove the temporary resource through the template.**

~~~bash
aws cloudformation deploy \
  --template-file cloud_form_vpc_tag_update.yaml \
  --stack-name ICTCLD505-P2-VPC \
  --region us-east-1 \
  --no-cli-pager
~~~

This reapplies the template that omits the temporary group. CloudFormation removes that resource from the existing VPC stack. The lab used this update to demonstrate resource deletion through IaC.

**CloudShell — inspect only the temporary group’s events.**

~~~bash
aws cloudformation describe-stack-events \
  --stack-name ICTCLD505-P2-VPC \
  --region us-east-1 \
  --query "StackEvents[?LogicalResourceId=='CFDeleteDemoSecurityGroup'].{Resource:LogicalResourceId,Status:ResourceStatus,GroupID:PhysicalResourceId}" \
  --output table \
  --no-cli-pager
~~~

This filters the event list to the temporary group and displays its physical ID and state. Our screenshot showed `CREATE_COMPLETE` and `DELETE_COMPLETE`. The events are displayed newest first, so the completed deletion appears above the completed creation.

### 9.3 Stop and start Apache

This test briefly takes the lab website offline. Use the recorded screenshot if the website is in use during the meeting.

**EC2 SSH — stop Apache and check its status.**

~~~bash
sudo systemctl stop httpd && systemctl is-active httpd
~~~

`systemctl stop httpd` stops Apache. After it succeeds, `systemctl is-active httpd` checks whether the service is running. Our result was `inactive`. The status command can return a non-zero exit code for an inactive service, which is expected in this check.

**EC2 SSH — restore Apache and check its status.**

~~~bash
sudo systemctl start httpd && systemctl is-active httpd
~~~

`systemctl start httpd` starts Apache again. The second command queries status and should print `active`. Refresh the HTTPS website to verify service from the browser.

## 10. Present Part 2.5 and obtain sign-off

### Before sharing your screen

1. Confirm the lab session is active and the region is `us-east-1`.
2. Confirm the current PC can reach the HTTPS site. Test login and locate the Strawberry Vanilla product before the meeting.
3. Open the working VPC, EC2 and RDS YAML files in your editor. Open CloudFormation **Stacks**, the portfolio **2.5** sign-off section, and the evidence screenshots.
4. Keep the test website credentials, database passwords and private key available off-screen.

### During the meeting

| Order | Show Elan | Say |
|---|---|---|
| 1 | The three CloudFormation templates | “This deployment uses a VPC for the network, EC2 for Apache and PHP, and private RDS for MySQL.” |
| 2 | VPC `Resources`, VPC `Outputs` and the matching imports in RDS and EC2 | “CloudFormation is declarative. The VPC exports the IDs for the web and database stacks. EC2’s Bash startup script gives Linux the installation steps in order.” |
| 3 | The demonstration path Elan asks to see from Section 1 | “The VPC comes first because the other stacks depend on it. I use the stack events and outputs to check the deployment.” |
| 4 | The RDS **available** result, web outputs and PHP health check | “RDS is private, and its security group allows MySQL traffic from the web security group. The health page checks Apache and PHP.” |
| 5 | The HTTPS login, product list and test cupcake with its photo | “This shows the full app. PHP reads the product data from RDS. A saved edit shows that the app can also write to it.” |
| 6 | The recorded VPC update, group removal, Apache service test and troubleshooting | “I changed a tag through YAML, removed a temporary resource through YAML, and checked the web service state from EC2.” |
| 7 | The Part 2.5 sign-off field in the portfolio | Request Elan’s signature and date once he approves the demonstration. Save the completed field as evidence. |

### Quick troubleshooting during the demonstration

| Symptom | What to check |
|---|---|
| CloudShell disconnected during deployment | Run the stack status query in the relevant section. Open **Events** to see whether it is complete, still running or failed. |
| Web stack is complete and the health page fails | Verify the latest `WebHealthUrl` and allow startup time. Confirm the EC2 instance has a public IP and the web security group permits port 80. |
| SSH times out | Verify the current public IP of your PC and `CFSSHIP`, the EC2 public IP and the lab session. |
| SSH rejects the key for bad permissions | Use the two Windows key permission commands in Section 6, then retry. |
| SQL returns `ERROR 1045` | Check which account the command uses and which password the current prompt expects. `admin` is for setup. `cupcakes_app` is for PHP. |
| HTTPS configuration references `localhost.crt` | Verify that you uploaded the corrected installer and run the Apache configuration check in Section 7.5. |
| Browser login works and the image is missing | Check the product’s configured image and upload it through **Update** if needed. The database stores the filename, and the EC2 web root stores the image file. |

## Reference material

- [Part 2 deployment package and README](https://chatgpt.com/library?file_id=libfile_2a52c1603a38819199a032ec00d50301&account_id=personal)
- [Elan’s three original YAML files explained line by line](https://chatgpt.com/library?file_id=libfile_7c5e061200688191bf5b749a9325a163&account_id=personal)
- [AWS CLI CloudFormation deploy command](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/deploy.html)
- [AWS CLI RDS instance options query](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-orderable-db-instance-options.html)
- [Amazon RDS TLS verification and certificate bundles](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)

