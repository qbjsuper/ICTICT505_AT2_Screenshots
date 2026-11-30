# Gorgeous Cupcakes

## ICTCLD505 AT2 Part 3

This package deploys the Gorgeous Cupcakes PHP application on Amazon EC2 and its MySQL database on Amazon RDS. CloudFormation provisions the network and both tiers. EC2 User Data installs Apache and PHP, downloads the application, loads the sample data into RDS, and checks that PHP can query the database.

The web server is in a public subnet and accepts HTTPS from the IPv4 address you specify. RDS is private and accepts MySQL connections from the web server's security group. AWS Secrets Manager generates separate credentials for database setup and application access.

## Template files

| File | Purpose |
| --- | --- |
| `gorgeous-cupcakes-p3-foundation.yaml` | Deploy the application stack for Part 3.2. |
| `gorgeous-cupcakes-p3-modify-add.yaml` | Update the EC2 Name tag and add a temporary route table for Part 3.3. |
| `gorgeous-cupcakes-p3-remove.yaml` | Remove the temporary route table from the application stack. |
| `gorgeous-cupcakes-p3-parameter.yaml` | Add the `DeploymentStage` parameter and use it as an EC2 tag for Part 3.5. |
| `gorgeous-cupcakes-p37-delete-demo.yaml` | Create the separate temporary stack used for the deletion exercise in Part 3.7. |

## Before deployment

- Open the AWS Learner Lab and start CloudShell in `us-east-1`, the Region used for this assessment.
- Check that the `vockey` key pair and `LabInstanceProfile` are available. The role attached to the EC2 instance profile must be able to read the two generated secrets.
- Use the current public IPv4 address of the computer you will use to open the site. Add `/32` to it.

## Deploy a new application stack

In CloudShell, open **Actions**, choose **Upload file**, and upload `gorgeous-cupcakes-p3-foundation.yaml`.

```bash
read -r -p 'Enter your public IPv4 address with /32: ' P3_ADMIN_CIDR
```

This saves your public IPv4 CIDR for the next command. The shell prompt returns after you press Enter.

```bash
aws cloudformation create-stack \
  --region us-east-1 \
  --stack-name gorgeous-cupcakes-p3 \
  --template-body "file://$HOME/gorgeous-cupcakes-p3-foundation.yaml" \
  --parameters "ParameterKey=AdminAccessCidr,ParameterValue=$P3_ADMIN_CIDR" \
  --no-cli-pager
```

This starts the deployment and returns a stack ID. The default blank `WebAccessCidr` allows HTTPS from the same address as `AdminAccessCidr`. If the browser uses a different public IPv4 address, set `WebAccessCidr` to that address with `/32`. Secrets Manager generates the passwords automatically.

## Verify and open the application

Use the CloudFormation **Stacks** page to confirm the new stack reaches `CREATE_COMPLETE`. For an existing stack, start here and check its current status. If deployment fails, open **Events** and read the reason for the first failed resource.

```bash
aws cloudformation describe-stacks \
  --region us-east-1 \
  --stack-name gorgeous-cupcakes-p3 \
  --query 'Stacks[0].Outputs[].{Output:OutputKey,Value:OutputValue}' \
  --output table \
  --no-cli-pager
```

This lists the stack outputs, including the website URL, health URL, EC2 instance ID, and RDS endpoint.

1. Open `WebApplicationUrl` in your browser to reach the Gorgeous Cupcakes login page. The lab uses a self-signed HTTPS certificate, so the browser may show a certificate warning.
2. Open `WebHealthUrl`. The message **Gorgeous Cupcakes database is ready** confirms that PHP can query RDS.

Keep the application stack available for the Part 3.10 demonstration. After sign-off, use CloudFormation to delete it when the lab resources are no longer needed.
