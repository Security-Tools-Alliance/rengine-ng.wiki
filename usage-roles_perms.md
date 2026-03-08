# 👥 Multiple Users, Roles and Permissions

Roles and Permissions! Begining reNgine-ng 2.0, we've taken your web application reconnaissance to a whole new level of control and security. Now, you can assign distinct roles to your team members—Sys Admin, Penetration Tester, and Auditor—each with precisely defined permissions to tailor their access and actions within the reNgine-ng ecosystem.

## ➕ Adding Users
You can add users from **Admin Settings** menu.

> [!CAUTION]
> Please note that, the admin settings menu is only accessible to Sys Admin or root user!

![](static/user/user-list.png)

Click on **+ Add User**

![](static/user/user-add.png)

You can assign below mentioned roles.

## Available Roles

  - Sys Admin: Sys Admin is a super user that has permission to modify system and scan-related configuration, **Secator configuration** (workflows, scans, tasks), create new users, and manage wordlists etc. Super user can initiate scans and subscans effortlessly.

  - Penetration Tester: Penetration Tester will be allowed to modify and initiate scans and subscans, add or update targets, etc. A penetration tester will not be allowed to modify system configurations. A penetration tester will also not be able to add or modify users.

  - Auditor: Auditor can only view and download the report. An auditor can not change any system or scan related configurations nor can initiate any scans or subscans.


## Disable Users

You can also disable users from Admin Settings page. On every user accounts, you will see an action button called **Disable User**, clicking on it will disable the user. A disabled user will not be able to access reNgine-ng.


## Changing Password

A Sys Admin can only change the password for other users. It is possible to change the password from the actions menu on each user.


## Changing Roles

A Sys Admin can also upgrade or downgrade the roles for any users from the same actions menu.
