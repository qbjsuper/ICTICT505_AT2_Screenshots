# ICTCLD505 AT2 · Part 3 Path A deployment instruction book

**Project** · Gorgeous Cupcakes staging  
**Environment** · AWS Academy Learner Lab, N. Virginia (`us-east-1`)  
**Goal** · Deploy one parameterised CloudFormation stack and demonstrate the full HTTPS website using its private MySQL database.

This walkthrough assumes Elan accepts the combined CloudFormation approach for Part 3. One YAML file creates the VPC, subnets, security groups, EC2 web host and private Single-AZ RDS instance. EC2 `UserData` installs Apache and PHP and creates a health page. After the stack is ready, use the proven Part 2 SQL import and installer over SSH to finish the website. In the demonstration, explain which steps the template performs and which steps you run on EC2.

| Where | What to do there |
| --- | --- |
| AWS CloudShell | Run the AWS CLI, upload the deployment files, and use SCP and SSH to reach EC2. |
| EC2 SSH session inside CloudShell | Check PHP, initialise MySQL, install the website, and verify Apache HTTPS. |
| Classroom PC | Extract the package, upload files in the browser, and verify the running website. |

## A1. Prepare the files and check the lab

Download [gorgeous-cupcakes-p3-foundation.yaml](https://chatgpt.com/library?file_id=libfile_f4458eca607081918b2862d64c0c89cd&account_id=personal) and the [Part 2 deployment package](https://chatgpt.com/library?file_id=libfile_2a52c1603a38819199a032ec00d50301&account_id=personal). Keep the ZIP and matching Learner Lab PEM key available. In A5 you can reuse the matching PEM already uploaded for Part 2. Start the Learner Lab, select **US East (N. Virginia)** in the AWS console and open **CloudShell → Actions → Upload file**. Upload the YAML.

**AWS CloudShell**

~~~bash
AWS_REGION=us-east-1
aws sts get-caller-identity --region "$AWS_REGION" --output table --no-cli-pager
~~~

The assignment stores the Region. `get-caller-identity` displays the AWS account and role. Check that they belong to this Learner Lab. `--output table` formats the reply and `--no-cli-pager` prints it directly.

~~~bash
TEMPLATE="$HOME/gorgeous-cupcakes-p3-foundation.yaml"
ls -l "$TEMPLATE"
~~~

The assignment names the uploaded YAML. `ls -l` shows that the file exists and prints its size. If the download was renamed, set `TEMPLATE` to the actual CloudShell path.

~~~bash
WEB_KEY=vockey
aws ec2 describe-key-pairs --region "$AWS_REGION" --key-names "$WEB_KEY" \
  --query 'KeyPairs[].{Name:KeyName,Type:KeyType}' --output table --no-cli-pager
~~~

`WEB_KEY` is the EC2 key pair you plan to use. The AWS command checks that it exists in N. Virginia and displays its name and type. Change the value if your PEM matches a different key pair.

~~~bash
aws ec2 describe-availability-zones --region "$AWS_REGION" \
  --filters Name=state,Values=available \
  --query 'AvailabilityZones[].ZoneName' --output table --no-cli-pager
~~~

This lists available AZs. Expect at least two. The database subnet group uses two private subnets in different AZs, and RDS launches one Single-AZ instance.

~~~bash
curl -4fsS --max-time 10 https://checkip.amazonaws.com/
~~~

Run this in **CloudShell**. It shows the outbound IPv4 seen by the IP-check service for this session. In A3, append `/32` and use it as `AdminAccessCidr` for SSH and the HTTP bootstrap check. The classroom browser has a separate access check in A8. If you change CloudShell sessions, check the outbound address again.

## A2. Select the MySQL version and prepare the password parameter

**AWS CloudShell**

~~~bash
DB_CLASS=db.t4g.micro
aws rds describe-orderable-db-instance-options --region "$AWS_REGION" \
  --engine mysql --db-instance-class "$DB_CLASS" \
  --query "sort(OrderableDBInstanceOptions[?StorageType=='gp3' && Vpc].EngineVersion)" \
  --output table --no-cli-pager
~~~

`DB_CLASS` selects the default lab RDS class. The AWS request lists orderable configurations for MySQL, and the query keeps those supporting `gp3` in a VPC. Choose an exact three-part version from the list. Prefer the version you used in Part 2 if it is still listed. If the table is empty, check permissions or change the class and repeat the check.

~~~bash
DB_PASSWORD_PARAMETER=/ictcld505/part3/rds/admin-password
aws ssm get-parameter --region "$AWS_REGION" --name "$DB_PASSWORD_PARAMETER" \
  --no-with-decryption --query 'Parameter.{Name:Name,Type:Type,Version:Version}' \
  --output table --no-cli-pager
~~~

The assignment selects the SecureString name used by the template. The AWS command displays only its name, type and version. Reuse the parameter if it holds the intended password. If AWS reports `ParameterNotFound`, create it below. For `AccessDeniedException`, check the Learner Lab session and permissions.

For a new parameter, generate and save an 8–41 character RDS administrator password in your password manager. Letters, digits, hyphens and underscores fit the RDS password rules. Paste the block before entering the password.

~~~bash
(
  IFS= read -r -s -p 'Enter the RDS admin password: ' RDS_PASSWORD || exit 1
  printf '\n'
  printf '%s' "$RDS_PASSWORD" | aws ssm put-parameter --region "$AWS_REGION" \
    --name "$DB_PASSWORD_PARAMETER" --type SecureString --tier Standard \
    --value file:///dev/stdin --no-overwrite --output json --no-cli-pager
)
~~~

`read -s` hides the password and `-r` preserves the input. The first `printf` starts a new line. The second passes the exact password to AWS CLI by standard input. The parentheses contain the password variable in a subshell. AWS encrypts the Standard SecureString using the default key and `--no-overwrite` protects an existing parameter. Expect version `1` for a new parameter. Repeat the metadata check and confirm the type is `SecureString`.

## A3. Deploy one stack with runtime parameters

**AWS CloudShell**

~~~bash
aws cloudformation validate-template --region "$AWS_REGION" \
  --template-body "file://$TEMPLATE" \
  --query 'Parameters[].{Name:ParameterKey,Default:DefaultValue}' \
  --output table --no-cli-pager
~~~

`file://` loads the local YAML for validation. The query prints the template parameters and defaults. Expect inputs including `AdminAccessCidr`, `DatabaseEngineVersion` and `DatabaseIdentifier`. This validation creates no AWS resources.

~~~bash
read -r -p 'Enter the CloudShell outbound IPv4 from A1 with /32: ' ADMIN_CIDR
read -r -p 'Enter the exact MySQL version from A2: ' DB_ENGINE_VERSION
STACK_NAME=ICTCLD505-P3-PathA
DB_IDENTIFIER=ictcld505-p3-patha-mysql
~~~

The first prompt stores the single-address CIDR for CloudShell SSH. The second stores the MySQL engine version. The assignments set a stack name and an RDS identifier. The RDS identifier intentionally differs from the YAML default `ictcld505-p3-mysql` so you can show Elan a clear runtime override. Choose a unique stack name and DB identifier if these values already belong to other work.

~~~bash
aws cloudformation deploy --region "$AWS_REGION" \
  --template-file "$TEMPLATE" --stack-name "$STACK_NAME" \
  --parameter-overrides \
    "AdminAccessCidr=$ADMIN_CIDR" \
    "DatabaseEngineVersion=$DB_ENGINE_VERSION" \
    "DatabaseIdentifier=$DB_IDENTIFIER" \
    "DatabaseInstanceClass=$DB_CLASS" \
    "DatabasePasswordParameterName=$DB_PASSWORD_PARAMETER" \
    "WebKeyName=$WEB_KEY" \
  --no-fail-on-empty-changeset --no-cli-pager
~~~

`deploy` creates and executes a change set using the one local template. `--parameter-overrides` passes each `Name=Value` at deployment time. CloudFormation resolves the stored password when it creates RDS. Expect a success message once the EC2 and RDS resources finish. An identical retry can report an empty change set. If CloudShell disconnects, check the stack before retrying.

~~~bash
aws cloudformation describe-stacks --region "$AWS_REGION" --stack-name "$STACK_NAME" \
  --query 'Stacks[0].{Status:StackStatus,Parameters:Parameters[*].[ParameterKey,ParameterValue],Outputs:Outputs[*].[OutputKey,OutputValue]}' \
  --output json --no-cli-pager
~~~

This reads the effective parameters, stack status and outputs. Expect `CREATE_COMPLETE` after the first deployment. Record `WebInstanceId`, `WebPublicIPv4`, `WebBootstrapHealthUrl` and `DatabaseEndpoint`. If a new CloudShell session has lost the variables, set the Region and stack name again before querying.

**Evidence** · `AT2_P03_Q02_A01_Runtime_Parameters_Stack_Complete.png`. Include the stack status and custom database identifier or selected engine version. Keep password values off screen.

## A4. Check EC2 and RDS

**AWS CloudShell**

~~~bash
WEB_INSTANCE_ID=$(aws cloudformation describe-stacks --region "$AWS_REGION" --stack-name "$STACK_NAME" \
  --query "Stacks[0].Outputs[?OutputKey=='WebInstanceId'].OutputValue | [0]" --output text --no-cli-pager)
aws ec2 describe-instances --region "$AWS_REGION" --instance-ids "$WEB_INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].{State:State.Name,PublicIPv4:PublicIpAddress,PrivateIPv4:PrivateIpAddress}' \
  --output table --no-cli-pager
~~~

The first command stores the instance ID from CloudFormation. The second displays the state and both IPv4 addresses. Expect `running`. Use the public address for SSH and HTTPS. Use the private address for the MySQL application user grant.

~~~bash
aws ec2 describe-instance-status --region "$AWS_REGION" --instance-ids "$WEB_INSTANCE_ID" \
  --include-all-instances \
  --query 'InstanceStatuses[].{State:InstanceState.Name,System:SystemStatus.Status,Instance:InstanceStatus.Status}' \
  --output table --no-cli-pager
~~~

This shows EC2's two health checks. Expect `ok` for both system and instance checks. If they are still initialising, wait briefly and check again before connecting.

~~~bash
aws rds describe-db-instances --region "$AWS_REGION" --db-instance-identifier "$DB_IDENTIFIER" \
  --query 'DBInstances[0].{Status:DBInstanceStatus,ID:DBInstanceIdentifier,Engine:EngineVersion,MultiAZ:MultiAZ,Public:PubliclyAccessible,Endpoint:Endpoint.Address}' \
  --output table --no-cli-pager
~~~

This looks up the exact RDS instance. Expect `available`, your custom ID and version, `MultiAZ: False` and `Public: False`. Copy the private endpoint hostname for A6.

~~~bash
aws ec2 get-console-output --region "$AWS_REGION" --instance-id "$WEB_INSTANCE_ID" --latest \
  --query Output --output text --no-cli-pager
~~~

This reads the boot log for the correct EC2 instance. On your first SCP or SSH connection, compare the presented SSH host fingerprint with the same key type in the EC2 boot log. If the log has yet to show the fingerprints, check again after cloud-init runs.

**Evidence** · `AT2_P03_Q02_A02_Private_Single_AZ_RDS.png`. Show the deployed RDS settings and engine version.

## A5. Transfer the files and open SSH from CloudShell

1. Extract the outer `ICTCLD505_Part2_Deployment_Package.zip` on the classroom PC.
2. In the same standard **AWS CloudShell** environment you used to deploy, choose **Actions → Upload file**. Upload `gorgeous_cupcakes_v1.sql`, `gorgeous_cupcakes_part2.zip` and `setup_gorgeous_cupcakes_part2.sh` from the extracted folder. Upload the matching `labsuser.pem` only if it is missing from CloudShell. The guide uses the default upload location, the CloudShell home directory.

~~~bash
ls -lh "$HOME/labsuser.pem" \
  "$HOME/gorgeous_cupcakes_v1.sql" "$HOME/gorgeous_cupcakes_part2.zip" \
  "$HOME/setup_gorgeous_cupcakes_part2.sh"
~~~

This checks that CloudShell has the private key and all three deployment files. Expect four filenames and their sizes. File contents stay out of the terminal output.

~~~bash
chmod 400 "$HOME/labsuser.pem"
~~~

This gives only the CloudShell file owner read permission to the key, which OpenSSH requires. Success normally returns quietly.

~~~bash
read -r -p 'Enter the Part 3 EC2 public IPv4 from A4: ' WEB_PUBLIC_IP
~~~

This saves the current Part 3 web server address. Use the public IPv4 shown for the **Part 3** web instance in A4. Enter the address without a protocol, port or `/32`.

~~~bash
ssh -4 -o ConnectTimeout=10 -i "$HOME/labsuser.pem" "ec2-user@$WEB_PUBLIC_IP"
~~~

This tests the SSH path from CloudShell and opens an EC2 shell on success. Compare a first-connection SSH host fingerprint with the same key type in the A4 EC2 boot log before accepting it. Expect an Amazon Linux banner and the `ec2-user` prompt. If it times out, use A9 to verify the stack's SSH source before proceeding.

~~~bash
exit
~~~

Run this at the **EC2** prompt after the SSH test. It closes that test session and returns you to **CloudShell**, where you uploaded the files.

~~~bash
scp -4 -o ConnectTimeout=10 -i "$HOME/labsuser.pem" \
  "$HOME/gorgeous_cupcakes_v1.sql" \
  "$HOME/gorgeous_cupcakes_part2.zip" \
  "$HOME/setup_gorgeous_cupcakes_part2.sh" \
  "ec2-user@${WEB_PUBLIC_IP}:~/"
~~~

Run this in **CloudShell**. It copies the three deployment files into the EC2 user's home directory. Expect each file to reach 100%. The PEM stays in CloudShell and is used for authentication.

~~~bash
ssh -4 -o ConnectTimeout=10 -i "$HOME/labsuser.pem" "ec2-user@$WEB_PUBLIC_IP"
~~~

This reconnects to EC2. Leave this session open for A6, A7 and the Apache checks in A8.

~~~bash
ls -lh "$HOME/gorgeous_cupcakes_v1.sql" "$HOME/gorgeous_cupcakes_part2.zip" \
  "$HOME/setup_gorgeous_cupcakes_part2.sh"
~~~

Run this on **EC2**. Expect all three files in the EC2 user's home directory. If anything is missing, check the SCP result in CloudShell and copy the missing file before importing.

~~~bash
curl -fsS --max-time 10 http://127.0.0.1/health.php
~~~

Run this on **EC2**. It checks Apache and PHP through loopback. Expect `Apache and PHP are ready`. If it fails, check the cloud-init log in A9 before importing data.

## A6. Initialise and verify the database

**EC2 SSH session**

~~~bash
read -r -p 'Enter the RDS endpoint hostname from A4: ' RDS_ENDPOINT
~~~

`read -r -p` prompts for the exact RDS hostname and stores it in `RDS_ENDPOINT`. Enter only the hostname, without a protocol or port. The variable is local to this SSH session.

~~~bash
curl -fsSL https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem -o "$HOME/rds-ca.pem"
~~~

This downloads the Amazon RDS CA bundle. `-f` checks for HTTP failures, `-sS` keeps progress quiet and prints errors, `-L` follows redirects, and `-o` saves the file where the MariaDB client and installer expect it. Expect no output on success.

Run the import once on a fresh database. The seed file inserts rows with fixed IDs. If this stack already has seeded products, skip the import and run the verification query. If a previous import stopped halfway, check the tables and error before retrying.

~~~bash
mariadb --host="$RDS_ENDPOINT" --user=admin --password \
  --ssl-ca="$HOME/rds-ca.pem" --ssl-verify-server-cert \
  < "$HOME/gorgeous_cupcakes_v1.sql"
~~~

`mariadb` connects from EC2 to private RDS. `--password` prompts for the RDS administrator password stored in Parameter Store. The TLS flags verify the RDS server certificate. `<` feeds the supplied SQL file into the client. Expect a quiet return when the import succeeds.

~~~bash
mariadb --host="$RDS_ENDPOINT" --user=admin --password \
  --ssl-ca="$HOME/rds-ca.pem" --ssl-verify-server-cert \
  --database=gorgeous_cupcakes \
  --execute="SHOW TABLES; SELECT COUNT(*) AS ProductCount FROM product;"
~~~

This opens the same verified connection and selects the `gorgeous_cupcakes` database. `SHOW TABLES` lists the imported tables and `SELECT COUNT(*)` counts the seeded products. Expect `category`, `product` and `user`, with `ProductCount` equal to `10` on a fresh import.

### Remove the supplied website demo account

The SQL package includes a sample website login. On a fresh lab database, remove that sample account before enabling the site. Sign up with your own test account in A8. This cleanup targets the supplied sample by both its username and email. The RDS administrator is a separate account.

~~~bash
mariadb --host="$RDS_ENDPOINT" --user=admin --password \
  --ssl-ca="$HOME/rds-ca.pem" --ssl-verify-server-cert --database=gorgeous_cupcakes <<'SQL'
DELETE FROM `user` WHERE username = 'admin' AND email = 'test@test.com';
SELECT ROW_COUNT() AS RemovedSampleUsers;
SQL
~~~

The client connects as the database administrator. The quoted `SQL` delimiter prevents Bash from interpreting SQL syntax. `DELETE` removes the matching seeded website account. `ROW_COUNT()` reports one removed row on the first run, or zero if it was already removed.

## A7. Install the full HTTPS website

**EC2 SSH session**

~~~bash
read -r -p 'Enter the EC2 private IPv4 from A4: ' EC2_PRIVATE_IP
~~~

This stores the private IP used in the MySQL account's host restriction. Use the EC2 instance's private address from the AWS CLI table. The public address is used later for HTTPS.

Generate and save a different **24–40 character alphanumeric** password for `cupcakes_app`. Keep it available for the installer. Run the next command by itself and wait for the EC2 shell prompt before pasting the SQL block.

~~~bash
IFS= read -r -s -p 'Enter the cupcakes_app password: ' CUPCAKES_DB_PASSWORD
printf '\n'
~~~

`IFS=` preserves the entered text, `-r` reads it literally and `-s` hides it. `printf` moves to a new line. Enter the application password at this prompt.

~~~bash
if [[ "$EC2_PRIVATE_IP" =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}$ &&
      "$CUPCAKES_DB_PASSWORD" =~ ^[A-Za-z0-9]{24,40}$ ]]; then
  mariadb --host="$RDS_ENDPOINT" --user=admin --password \
    --ssl-ca="$HOME/rds-ca.pem" --ssl-verify-server-cert <<SQL
CREATE USER IF NOT EXISTS 'cupcakes_app'@'$EC2_PRIVATE_IP' IDENTIFIED BY '$CUPCAKES_DB_PASSWORD' REQUIRE SSL;
GRANT SELECT, INSERT, UPDATE, DELETE ON gorgeous_cupcakes.* TO 'cupcakes_app'@'$EC2_PRIVATE_IP';
SHOW GRANTS FOR 'cupcakes_app'@'$EC2_PRIVATE_IP';
SQL
else
  printf '%s\n' 'Check the EC2 private IPv4 and the 24-40 character application password.'
fi
unset CUPCAKES_DB_PASSWORD
~~~

- `[[ … =~ … ]]` checks both inputs before Bash inserts them into SQL. `else` prints a message if the format check fails, and `fi` closes the conditional.
- `mariadb … <<SQL` connects over verified TLS and sends the SQL lines to RDS. Enter the **RDS administrator password** when the client prompts.
- `CREATE USER IF NOT EXISTS` creates the service account for this EC2 private IP. `REQUIRE SSL` requires an encrypted database connection. On a retry, an existing account keeps its original password. Use that password when prompted by the installer.
- `GRANT` limits the account to reading and writing application rows in `gorgeous_cupcakes`. `SHOW GRANTS` displays its permissions. Capture only the four data privileges if you need evidence.
- `unset` clears the temporary password variable after the block. Keep the saved application password for the next step.

~~~bash
read -r -p 'Enter the EC2 public IPv4 from A4: ' EC2_PUBLIC_IP
~~~

This stores the public address for the website certificate and HTTPS URL. Enter the public address only. It is the same value you used for the SSH connection.

~~~bash
bash -n "$HOME/setup_gorgeous_cupcakes_part2.sh" && \
  bash "$HOME/setup_gorgeous_cupcakes_part2.sh" "$RDS_ENDPOINT" "$EC2_PUBLIC_IP"
~~~

`bash -n` checks the script's syntax. `&&` starts installation only if that check succeeds. The second `bash` passes the private RDS hostname and the EC2 public address to the tested Part 2 installer. At its hidden prompt, enter the **cupcakes_app password**. The installer checks the MySQL connection, copies the site, configures HTTPS, grants Apache write access to the image upload folder and checks the HTTPS login page. Expect `ProductCount`, `Syntax OK` and `HTTPS login page verified with a working RDS connection`. Record the printed site URL and SHA-256 fingerprint. If the installer reaches `Syntax OK` and the local check immediately fails on port 443, use A9 to check the listener and restart Apache. Then use A8.1 to repeat the local check.

**Evidence** · `AT2_P03_Q02_A03_SQL_Seed_And_HTTPS_Installer.png`. Capture the successful database check and login-page verification without any password in view. Use the A8.1 retest for the login-page evidence if the installer’s first check failed.

## A8. Verify HTTPS and allow the classroom browser

### A8.1. Verify the app from EC2 first

**EC2 SSH session**

~~~bash
curl -fsS --max-time 10 \
  --cacert /etc/pki/tls/certs/apache-selfsigned.crt \
  --connect-to "$EC2_PUBLIC_IP:443:127.0.0.1:443" \
  "https://$EC2_PUBLIC_IP/view/login_form.php" \
  -o /tmp/cupcakes-path-a-login.html -w 'HTTP %{http_code}\n'
~~~

This connects to Apache on EC2's loopback address while verifying the certificate against the public IPv4 in the URL. It saves the body and prints `HTTP 200` when the login route responds successfully. If you opened a new SSH session, set `EC2_PUBLIC_IP` using the A7 prompt first. If you get a connection failure on port 443, use the listener and restart checks in A9.

~~~bash
grep -F 'Please login to continue.' /tmp/cupcakes-path-a-login.html
~~~

This looks for the expected login-page text in the HTTPS response. Expect the line that contains it. The login page opens a PHP database connection before rendering.

~~~bash
openssl x509 -in /etc/pki/tls/certs/apache-selfsigned.crt -noout -fingerprint -sha256
~~~

This prints the lab site's certificate fingerprint from EC2. Keep the value handy to compare with the certificate shown in the browser's trust prompt.

### A8.2. Identify and allow the browser address

The installer sets Apache's `Require ip` to the source of your SSH connection. With CloudShell, the classroom browser may use a different address. **Use the address Apache records for the request to the website.** During Part 2, the address recorded for the classroom request differed from the browser's IP-check result. Keep `AdminAccessCidr` set for CloudShell SSH.

1. On the classroom PC, open `https://EC2_PUBLIC_IP/view/login_form.php` using the Part 3 public address from A4. The lab certificate is self-signed. Compare its SHA-256 fingerprint with A8.1 before proceeding through the browser's trust prompt.
2. If the page loads, go to A8.3. If it returns **403**, start the log command below on EC2 and press **Ctrl+F5** in the classroom browser.

~~~bash
sudo tail -n 0 -F /var/log/httpd/error_log /var/log/httpd/ssl_error_log
~~~

This follows new Apache errors. Find the fresh `AH01630` entry for your browser request to `view/login_form.php`. Read the IPv4 in `[client IP:PORT]` and omit the port. Use the entry that appears as you refresh. Press **Ctrl+C** at the EC2 terminal to stop following logs. If no matching entry appears, recheck the Part 3 public IPv4 and the request before editing Apache.

~~~bash
read -r -p 'Enter the classroom IPv4 from the Apache client log: ' DEMO_BROWSER_IP
~~~

This stores the browser's source address for the targeted configuration edit. Paste only the IPv4 address.

~~~bash
if [[ "$DEMO_BROWSER_IP" =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}$ ]]; then
  sudo sed -Ei.before-classroom \
    "s/^[[:space:]]+Require[[:space:]]+ip[[:space:]].*$/            Require ip $DEMO_BROWSER_IP/" \
    /etc/httpd/conf.d/00-gorgeous-cupcakes.conf
else
  printf '%s\n' 'Enter the IPv4 from the fresh log entry before editing Apache.'
fi
~~~

The condition checks the address format. `sed` changes the app's `Require ip` line and backs up the preceding configuration as `00-gorgeous-cupcakes.conf.before-classroom`. It normally returns quietly. The installer sets `Require local` separately, so you can still use the loopback test.

~~~bash
sudo grep -n 'Require ip' /etc/httpd/conf.d/00-gorgeous-cupcakes.conf
~~~

This prints the saved rule and its line number. Confirm that it shows the client IPv4 from the classroom request.

~~~bash
sudo apachectl configtest && sudo systemctl reload httpd
~~~

`configtest` checks the edited file. Expect `Syntax OK`. The reload applies the rule only if the configuration check passes. Refresh the classroom browser and expect the login form.

### A8.3. Demonstrate the running app

1. Choose **Sign up** and create a test website account.
2. Sign in and open **View All Products**. Check that the seeded products load.
3. Add one test item, such as **AT2 Path A Test Cupcake**. Select a category and upload a valid JPG under 500 KB.
4. Refresh the product list. Confirm the record and image still display. MySQL stores the product fields and image filename. EC2 stores and serves the image.

**Evidence** · `AT2_P03_Q02_A04_Gorgeous_Cupcakes_HTTPS_Product.png`. Show the HTTPS website and the test product after refreshing. If you only need one application screenshot, capture this one.

## A9. Troubleshoot from the terminal

| Symptom | Check |
| --- | --- |
| CloudFormation fails to create the stack | Use the failure events below. Check for an unsupported MySQL class/version pair, a missing key pair, an unresolved password parameter or a duplicate DB identifier. |
| SCP or SSH times out | Compare the current CloudShell outbound IPv4 with `AdminAccessCidr` and the Part 3 EC2 web security group's inbound TCP 22 rule. Check the EC2 public IPv4 and status in A4. |
| SSH says `Permission denied (publickey)` | Check username `ec2-user`, the key pair selected in A1 and its matching PEM file. For a cloud key permission error, use the `chmod` step in A5. |
| The PHP health page fails | Check the latest cloud-init log and the two services on EC2. CloudFormation can reach `CREATE_COMPLETE` before EC2 startup commands finish. |
| MariaDB says `ERROR 1045` | Check which password the current prompt expects. MariaDB's `--user=admin` prompt expects the RDS administrator password. The Part 2 installer expects the `cupcakes_app` password. |
| The app password is rejected after recreating EC2 | Check the new EC2 private IPv4 against the MySQL account's allowed host. Reapply A7 for the current private IPv4. |
| HTTPS gives a certificate error | Verify the current public IP and compare the certificate fingerprint with A8.1. If the EC2 public IPv4 changed, rerun the installer with the current address, then repeat the A8 browser check. |
| HTTPS gives `403` from a different connection | Use the matching Apache log entry in A8.2 to verify the browser's source address and apply it to the site's `Require ip` rule. |
| The page says `Database connection unavailable` | Check RDS is available, the application account host and password match, and the website can validate the RDS certificate. Use the A7 installer output and Apache logs to locate the failure. |

### If the CloudShell SSH source changed

In **CloudFormation → ICTCLD505-P3-PathA → Update**, choose the current template and set `AdminAccessCidr` to the current CloudShell outbound IPv4 with `/32`. Keep the other parameter values and review the proposed changes before applying. Wait for `UPDATE_COMPLETE`, verify TCP 22 on the web security group and repeat the SSH test in A5. If the source address is already correct, review the EC2 public IPv4 and status checks in A4.

**AWS CloudShell**

~~~bash
aws cloudformation describe-stack-events --region "$AWS_REGION" --stack-name "$STACK_NAME" \
  --query "StackEvents[?contains(ResourceStatus, 'FAILED')].{Resource:LogicalResourceId,Status:ResourceStatus,Reason:ResourceStatusReason}" \
  --output table --no-cli-pager
~~~

This filters the CloudFormation event history to failed resources. Read the failure reason for the first resource that failed during your attempt. If the stack is in `ROLLBACK_COMPLETE`, resolve the cause before creating a new stack or deleting the failed attempt. Check any existing resources before choosing a new database identifier.

**EC2 SSH session**

~~~bash
sudo tail -n 80 /var/log/cloud-init-output.log
systemctl is-active httpd php-fpm
~~~

`tail -n 80` shows the end of the startup log, where package and health-check errors appear. `systemctl is-active` checks Apache and PHP-FPM. Expect two `active` lines. Focus on the first reported startup error if either service is inactive.

~~~bash
sudo apachectl configtest
sudo tail -n 60 /var/log/httpd/error_log
~~~

`apachectl configtest` checks Apache configuration and should report `Syntax OK`. `tail` displays recent Apache errors, such as a PHP or database connection failure. Run these checks before restarting or changing the service.

~~~bash
sudo ss -ltnp 'sport = :443'
~~~

This checks for a listener on HTTPS port 443. Expect an `httpd` listener. If the installer just added SSL and there is no listener, run the restart below.

~~~bash
sudo apachectl configtest && sudo systemctl restart httpd
~~~

The first command should print `Syntax OK`. The second restarts Apache only after that check succeeds, so the service can load the SSL module and bind port 443. Check the listener again, then repeat A8.1. If the restart fails, check the Apache logs.

## A10. Demonstrate the deployment to Elan

| Order | What to show | What you can say |
| --- | --- | --- |
| 1 | The one YAML file and its `Parameters`, `Resources` and `Outputs` | “I combined the VPC, EC2 and RDS resources into one CloudFormation template. The web server is in a public subnet, and MySQL is in a private RDS subnet group.” |
| 2 | A3 terminal output with the custom `DatabaseIdentifier` and engine version | “The YAML defaults to `ictcld505-p3-mysql`. I supplied `ictcld505-p3-patha-mysql` at deployment time. This output shows CloudFormation used my value.” |
| 3 | A4 output with the same RDS identifier, `available`, `MultiAZ: False` and `Public: False` | “RDS created the private Single-AZ MySQL instance with the version I passed in. The database security group accepts MySQL traffic from the web server's security group.” |
| 4 | A7 installer output and the site in A8 | “EC2 UserData installed Apache and PHP. I then imported the database and used the Part 2 installer to deploy the site and configure HTTPS. This product and image show what the application saved.” |

For **3.2**, the most direct screenshots are **A01** for the runtime values and stack result and **A04** for the working site. Keep A02 and A03 if your portfolio needs the database or installer evidence. Retain the stack until the required demonstration and sign-off are complete.

### Completion check

- [ ] One CloudFormation stack shows the runtime parameters and a successful status.
- [ ] RDS is available, private and Single-AZ.
- [ ] Apache and PHP respond, and the installer verifies the HTTPS login page.
- [ ] A website login can read the catalogue and show the saved product and image after refreshing.
- [ ] The screenshots and template are ready to show Elan.

## A11. Clean up after sign-off

If you uploaded a PEM copy to CloudShell and have finished using SSH for the lab, return to the CloudShell prompt and remove that copy.

~~~bash
rm -i -- "$HOME/labsuser.pem"
~~~

This prompts before deleting the uploaded CloudShell key file. Confirm after you finish SSH work and while you still have the original key.

### Remove the Path A stack

Only run this after you no longer need the stack and have saved the required evidence and data. Verify `STACK_NAME` names the Part 3 Path A stack. Deleting it removes the EC2 host and its local uploaded files. The template does not specify an RDS deletion policy, so CloudFormation normally takes a final snapshot for this standalone RDS instance. Check your Learner Lab's remaining resources and snapshots after cleanup.

**AWS CloudShell**

~~~bash
aws cloudformation delete-stack --region "$AWS_REGION" --stack-name "$STACK_NAME" --no-cli-pager
~~~

This starts deletion of the named stack and its resources. Expect a quiet return after AWS accepts the request. If AWS reports a failure, check the stack events before taking further action.

~~~bash
aws cloudformation wait stack-delete-complete --region "$AWS_REGION" --stack-name "$STACK_NAME" --no-cli-pager
~~~

This waits for CloudFormation to finish deleting the stack. Expect a quiet return on success. If the waiter reports failure, use the event check in A9. The pre-existing SecureString is a separate resource created in A2. Keep it while any deployment uses it.

~~~bash
aws rds describe-db-snapshots --region "$AWS_REGION" --db-instance-identifier "$DB_IDENTIFIER" \
  --query 'DBSnapshots[].{Snapshot:DBSnapshotIdentifier,Status:Status}' --output table --no-cli-pager
~~~

This checks for snapshots associated with the database identifier. If a snapshot remains, the table shows its name and state. Decide whether to keep it based on your lab instructions and data needs.

## References

- [Part 2.5 demonstration workbook](https://chatgpt.com/library?file_id=libfile_654d3122d0d88191a2912d1caf703556&account_id=personal)
- [AWS CloudShell getting started](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html)
- [Apache IP-based access rules](https://httpd.apache.org/docs/2.4/mod/mod_authz_host.html#reqip)
- [Apache listener configuration](https://httpd.apache.org/docs/2.4/bind.html)
- [AWS CLI CloudFormation deploy](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/deploy.html)
- [CloudFormation secure references](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references.html)
- [CloudFormation deletion policy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)
- [Amazon RDS TLS certificate bundles](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)
