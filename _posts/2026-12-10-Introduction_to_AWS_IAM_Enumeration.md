---
title: "Cybr - Introduction to AWS IAM Enumeration"
date: 2026-12-10 14:40:57 +0800
categories: [Security Labs, Cybr, Hack Smarter]
tags: [AWS]
---

# Introduction to AWS IAM Enumeration

# Introduction

> This lab is created by [Cybr Training](https://cybr.com/hands-on-labs/lab/introduction-to-aws-iam-enumeration/), and is included as a part of the Introduction to AWS Pentesting course on HackSmarter.
{: .prompt-tip }

## Objectives

- Configure the AWS CLI with access keys and named profiles.
- Enumerate IAM users and read their inline and managed policies.
- Enumerate IAM groups, their members, and the policies attached to them.
- Enumerate IAM roles, who can assume them, and what they allow.
- Read an IAM policy document to work out which actions it permits.

## Scenario

Instead of this lab environment providing you console access, we purposefully only generated access keys so you can get familiar with the AWS CLI - a critical tool to know how to use as an AWS Cloud Security Engineer (or really just about most technical AWS cloud roles).

---

# Manual Enumeration

## Setup

To kick-start, I configure the received credentials in a new `cybr` profile.

```bash
└─$ aws configure --profile cybr

Tip: You can deliver temporary credentials to the AWS CLI using your AWS Console session by running the command 'aws login'.

AWS Access Key ID [None]: XXXXXXXXXXXXXXXXXXXXX
AWS Secret Access Key [None]: YYYYYYYYYYYYYYYYY
Default region name [None]: us-east-1
Default output format [None]: json
```

After that, check if the profile is set up correctly.

```bash
└─$ aws sts get-caller-identity --profile cybr
{
    "UserId": "AIDAY72SATKJJYDENMX4R",
    "Account": "618110425746",
    "Arn": "arn:aws:iam::618110425746:user/Joel"
}
```

With the working profile, I can proceed to the enumerations.

---

## User Enumeration

The `get-user` command helps me to learn more about the current user Joel.

```bash
└─$ aws iam get-user --profile cybr
{
    "User": {
        "Path": "/",
        "UserName": "Joel",
        "UserId": "AIDAY72SATKJJYDENMX4R",
        "Arn": "arn:aws:iam::618110425746:user/Joel",
        "CreateDate": "2026-12-10T04:01:36+00:00"
    }
}
```

To list out all the users, use `list-users`.

```bash
─$ aws iam list-users --profile cybr
{
    "Users": [
        {
            "Path": "/",
            "UserName": "Chris",
            "UserId": "AIDAY72SATKJN4RLHYP5K",
            "Arn": "arn:aws:iam::618110425746:user/Chris",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        },
        {
            "Path": "/",
            "UserName": "Joel",
            "UserId": "AIDAY72SATKJJYDENMX4R",
            "Arn": "arn:aws:iam::618110425746:user/Joel",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        },
        {
            "Path": "/",
            "UserName": "Mary",
            "UserId": "AIDAY72SATKJNUS6PXUKF",
            "Arn": "arn:aws:iam::618110425746:user/Mary",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        },
        {
            "Path": "/",
            "UserName": "Mike",
            "UserId": "AIDAY72SATKJCFQ7PE3RL",
            "Arn": "arn:aws:iam::618110425746:user/Mike",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        }
    ]
}
```

So I now know the current setup has 4 users.

---

## Access Key Enumeration

It is always good to check if there is other access keys. `list-access-key` will do the job.

```bash
└─$ aws iam list-access-keys --profile cybr
{
    "AccessKeyMetadata": [
        {
            "UserName": "Joel",
            "AccessKeyId": "XXXXXXXXXXXXXXXXXXXXX",
            "Status": "Active",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        }
    ]
}
```

There is only one access key. 

---

## User Policy Enumeration

To enumerate the applied policies on Joel, use `list-user-policies`  and supply the username with `--user-name`.

```bash
└─$ aws iam list-user-policies --user-name joel --profile cybr
{
    "PolicyNames": [
        "AllowEnumerateRoles"
    ]
}
```

There is a policy named `AllowEnumerateRoles`. I can read its details with `get-user-policy` with `--policy-name` specifying the name of the policy.

```bash
└─$ aws iam get-user-policy --user-name joel --policy-name AllowEnumerateRoles --profile cybr                                                                                                                                             
{
    "UserName": "joel",
    "PolicyName": "AllowEnumerateRoles",
    "PolicyDocument": {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Action": [
                    "iam:GetRole",
                    "iam:GetRolePolicy",
                    "iam:ListRoles",
                    "iam:ListRolePolicies"
                ],
                "Effect": "Allow",
                "Resource": "*",
                "Sid": "AllowEnumerateRoles"
            }
        ]
    }
}
```

The wildcard (`*`) in the resource makes Joel powerful. He can also enumerate roles, as the name of the policy `AllowEnumerateRoles` suggest.

---

## Group and Group Policy Enumeration

Before enumerating the roles, I also enumerate the available groups. 

```bash
└─$ aws iam list-groups --profile cybr                                                                                                                                                                                                      
{
    "Groups": [
        {
            "Path": "/",
            "GroupName": "Developers",
            "GroupId": "AGPAY72SATKJONDEWMGFB",
            "Arn": "arn:aws:iam::618110425746:group/Developers",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        },
        {
            "Path": "/",
            "GroupName": "Infrastructure",
            "GroupId": "AGPAY72SATKJBMPQVLNP6",
            "Arn": "arn:aws:iam::618110425746:group/Infrastructure",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        }
    ]
}
```

I found there are two available groups: Developers and Infrastructure.

Maybe `joel` is inside one of the groups? Use `list-groups-for-user` to check.

```bash
└─$ aws iam list-groups-for-user --user-name joel --profile cybr
{
    "Groups": [
        {
            "Path": "/",
            "GroupName": "Developers",
            "GroupId": "AGPAY72SATKJONDEWMGFB",
            "Arn": "arn:aws:iam::618110425746:group/Developers",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        }
    ]
}
```

It is also good to know who is in the Developers group. `get-group` can help to check that.

```bash
└─$ aws iam get-group --group-name Developers --profile cybr
{
    "Users": [
        {
            "Path": "/",
            "UserName": "Mike",
            "UserId": "AIDAY72SATKJCFQ7PE3RL",
            "Arn": "arn:aws:iam::618110425746:user/Mike",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        },
        {
            "Path": "/",
            "UserName": "Joel",
            "UserId": "AIDAY72SATKJJYDENMX4R",
            "Arn": "arn:aws:iam::618110425746:user/Joel",
            "CreateDate": "2026-12-10T04:01:36+00:00"
        }
    ],
    "Group": {
        "Path": "/",
        "GroupName": "Developers",
        "GroupId": "AGPAY72SATKJONDEWMGFB",
        "Arn": "arn:aws:iam::618110425746:group/Developers",
        "CreateDate": "2026-12-10T04:01:36+00:00"
    }
}
```

Usually, there are policies applied to group. I can list them out with `list-group-polices`

```bash
└─$ aws iam list-group-policies --group-name Developers --profile cybr
{
    "PolicyNames": [
        "Developers-policy"
    ]
}
```

To know more about the `Dvelopers-policy`, the `get-group-policy` command can retrieve the policy for me.

```bash
└─$ aws iam get-group-policy --group-name Developers --policy-name Developers-policy --profile cybr                                                                                                                                         
{
    "GroupName": "Developers",
    "PolicyName": "Developers-policy",
    "PolicyDocument": {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Action": [
                    "iam:ListAccessKeys"
                ],
                "Effect": "Allow",
                "Resource": [
                    "arn:aws:iam::618110425746:user/Joel",
                    "arn:aws:iam::618110425746:user/Mike"
                ],
                "Sid": "ListAccessKeysOnDevUsers"
            },
            {
                "Action": [
                    "iam:ListGroupPolicies",
                    "iam:ListAttachedPolicies",
                    "iam:ListPolicyVersions",
                    "iam:ListUserPolicies",
                    "iam:ListAttachedUserPolicies",
                    "iam:ListUsers",
                    "iam:ListGroups",
                    "iam:ListGroupsForUser",
                    "iam:GetPolicy",
                    "iam:GetPolicyVersion",
                    "iam:GetUser",
                    "iam:GetUserPolicy",
                    "iam:GetGroupPolicy",
                    "iam:GetGroup",
                    "iam:ListAttachedGroupPolicies"
                ],
                "Effect": "Allow",
                "Resource": "*",
                "Sid": "IAMReadOnly"
            }
        ]
    }
}
```

The wildcard appears again in the resources, and  `Developers-Policy` brings Joel many privileges.

---

## Role Enumeration

Previous, I found that Joel is applied with `AllowEnumerateRoles` policy, which allows him to enumerate the roles.

The `list-roles` command will return the roles.

```bash
aws iam list-roles --profile cybr
```

However, there are too many roles; therefore, I used a query to show only `SupportRole`.

```bash
└─$ aws iam list-roles  --query "Roles[?RoleName=='SupportRole']" --profile cybr                                                                                                                                                            
[
    {
        "Path": "/",
        "RoleName": "SupportRole",
        "RoleId": "AROAY72SATKJA2IZ27RML",
        "Arn": "arn:aws:iam::618110425746:role/SupportRole",
        "CreateDate": "2026-12-10T04:01:36+00:00",
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": {
                        "AWS": "arn:aws:iam::618110425746:root"
                    },
                    "Action": "sts:AssumeRole",
                    "Condition": {
                        "ArnEquals": {
                            "aws:PrincipalArn": "arn:aws:iam::618110425746:user/Mary"
                        }
                    }
                }
            ]
        },
        "Description": "Assumable role for internal support",
        "MaxSessionDuration": 3600
    }
]
```

It seems that Mary can assume to the `SupportRole`.

To learn more about the inline policies, use the `list-role-policies` command.

```bash
└─$ aws iam list-role-policies --role-name SupportRole --profile cybr                                                                                                                                                    
{
    "PolicyNames": [
        "AllowS3FullAccessForRole"
    ]
}
```

Finally, the `get-role-policy` command helps you learn more about the applied `AllowS3FullAccessForRole` policy.

```bash
─$ aws iam get-role-policy --role-name SupportRole --policy-name AllowS3FullAccessForRole --profile cybr                                                                                                                                   
{
    "RoleName": "SupportRole",
    "PolicyName": "AllowS3FullAccessForRole",
    "PolicyDocument": {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Action": [
                    "s3:*"
                ],
                "Effect": "Allow",
                "Resource": "*",
                "Sid": "AllowS3FullAccess"
            }
        ]
    }
}
```

So the inline policy gives Mary full S3 bucket access.

---

# Pacu

[Pacu](https://github.com/rhinosecuritylabs/pacu) can help a lot in AWS Enumeration.
> Pacu is an open-source AWS exploitation framework, designed for offensive security testing against cloud environments.


## Setup

To start using Pacu, simply set the access keys. 

```bash
Pacu (cybr:No Keys Set) > set_keys
Setting AWS Keys...
Press enter to keep the value currently stored.
Enter the letter C to clear the value, rather than set it.
If you enter an existing key_alias, that key's fields will be updated instead of added.
Key alias must be at least 2 characters

Key alias [None]: intro_to_aws_iam_enum
Access key ID [None]: XXXXXXXXXXXXXXXXX
Secret access key [None]: YYYYYYYYYYYYYYYYYYYY
Session token (Optional - for temp AWS keys only) [None]: 

Keys saved to database.
```

Alternative, you can import the AWS profile directly.

```bash
Pacu (cybr:intro_to_aws_iam_enum) > import_keys cybr
  Imported keys as "imported-cybr"
```

If you use the `whoami` command, you will see the key is imported successfully.

```bash
Pacu (cybr:intro_to_aws_iam_enum) > whoami
{
  "UserName": null,
  "RoleName": null,
  "Arn": null,
  "AccountId": null,
  "UserId": null,
  "Roles": null,
  "Groups": null,
  "Policies": null,
  "AccessKeyId": "XXXXXXXXXXXXXXXXX",
  "SecretAccessKey": "YYYYYYYYYYYYYY********************",
  "SessionToken": null,
  "KeyAlias": "cybr",
  "PermissionsConfirmed": null,
  "Permissions": {
    "Allow": {},
    "Deny": {}
  }
```

---

## Enumeration

To learn about the available IAM modules, use `search iam`.

There is one module called `iam__enum_users_roles_policies_groups`, which will do all the enumerations across users, roles, policies, groups for me.

```bash
Pacu (cybr:intro_to_aws_iam_enum) > use iam__enum_users_roles_policies_groups
  Running module iam__enum_users_roles_policies_groups...
[iam__enum_users_roles_policies_groups] Found 4 users
[iam__enum_users_roles_policies_groups] Found 21 roles
[iam__enum_users_roles_policies_groups] No Policies Found
[iam__enum_users_roles_policies_groups]   FAILURE: MISSING NEEDED PERMISSIONS
[iam__enum_users_roles_policies_groups] Found 2 groups
[iam__enum_users_roles_policies_groups] iam__enum_users_roles_policies_groups completed.

[iam__enum_users_roles_policies_groups] MODULE SUMMARY:

  4 Users Enumerated
  21 Roles Enumerated
  0 Policies Enumerated
  2 Groups Enumerated
  IAM resources saved in Pacu database.
```

Additionally, I also run the `iam__enum_permissions` module to check for available permissions for Joel.

```bash
Pacu (cybr:intro_to_aws_iam_enum) > use iam__enum_permissions
  Running module iam__enum_permissions...
[iam__enum_permissions] Confirming permissions for users:
[iam__enum_permissions]   Joel...
[iam__enum_permissions]     Confirmed Permissions for Joel
[iam__enum_permissions] iam__enum_permissions completed.

[iam__enum_permissions] MODULE SUMMARY:

  20 Confirmed permissions for user: Joel.
   0 Confirmed permissions for 0 role(s).
   0 Unconfirmed permissions for 0 user(s).
   0 Unconfirmed permissions for 0 role(s).
Type 'whoami' to see detailed list of permissions.
```

To view the results, use `whoami` or `data`. Use `data iam` to show only IAM-related data.