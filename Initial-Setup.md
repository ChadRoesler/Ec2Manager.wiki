# AWS Configuration
To start using Ec2 Manager, you will need at least an Ec2 Instance, with a role assigned to it that has the permission to DescribeSecret and GetSecretValue

You will also need to create an IAM User in the accounts that you will want to list ec2 instances from.
This User will need permissions to DescribeInstances, StartInstances, and RebootInstances.

You will need to store the Secret Keys of the IAM Users in the hosting account's SecretsManager as Other Secrets, with just the secret key in the plain text section.

# Configure your OIDC application 😐 

This is different per OIDC app.
See the side bar on known good configs.