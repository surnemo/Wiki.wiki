Application Info:

Vendor : [Insperity](http://www.orgplus.com/)

Application type : Chart Application stating who reports to who and organising workforce.

Steps to App-V :

1. Gather all install and license data/keys/etc.
2. Install to default location within C:\PVAD

     a. Do not display a shortcut to the desktop

     b. Do not enable the OrgPlus Toolbar for MS Office apps.
3. Launch the application to finish "First Run" items/settings.

4. Input the appropriate license key and email address info.

5 . Continue to customize the package.

6 . Remove IE from the package under "Shortcuts and FTAs"

7 . Check all checkboxes under "Advanced"

8 . Remove "AppData" from Package Files

9 . Remove "AltUserName" from HKCU:\USERSID\Software\HumanConcepts\Orgplus 8\Settings

10 . Remove "UserName" from HKCU:\USERSID\Software\HumanConcepts\Orgplus 8\UsrProfiles

11 . Export the "License" registry key to inject into the package at a later time with RES and delete the key from the package.

12 . Save and test the package.