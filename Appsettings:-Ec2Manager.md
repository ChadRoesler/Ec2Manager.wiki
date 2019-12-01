# Aws Site Settings

**EnableReboot: (bool)**

Will you allow the users to reboot machines?  This is will be overridden by OIDC claims account management if it exists.

***

**Accounts: (list\<Accounts\>)**

The list of account Objects.

Account objects are as follows:
* AccountName: Name of the account you want to display.
* SecretName: The Name of the Secret that stores the SecretKey
* AccessKey: The AccessKey of the Account
* Region: The Region of the Account
* NameTag:  The tag on the Ec2 Instance to display in the name column.
* TagToSearch:  The tag to search using the SearchString Attribute on when listing Ec2 Instances.
* SearchString:  The RegEx search string used to list Ec2 Instances that