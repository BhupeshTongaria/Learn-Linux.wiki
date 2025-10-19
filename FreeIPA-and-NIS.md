- FreeIPA: An open-source identity management system that integrates LDAP, Kerberos, DNS, and more for centralized authentication and authorization.
- NIS (Network Information Service): A legacy directory service protocol used to distribute system configuration data like user and host names across UNIX networks


Command / Action | NIS Command | FreeIPA Command | Description
-- | -- | -- | --
Create a user | sudo useradd -m btongaria | ipa user-add btongaria --first=... --last=... | Adds a new user to the system
Set user password | sudo passwd btongaria | ipa passwd btongaria | Sets or updates user password
View user entry | cat /etc/passwd \| grep btongaria | ipa user-show btongaria | Displays user details
Check password file | /etc/shadow | Not applicable | Shows encrypted passwords (local only)
Create a group | sudo groupadd developers | ipa group-add developers | Adds a new group
Add user to group | sudo usermod -aG developers btongaria | ipa group-add-member developers --users=btongaria | Adds user to a group
View group entry | cat /etc/group \| grep developers | ipa group-show developers | Displays group details
List user’s groups | groups btongaria | ipa user-show btongaria | Lists all groups a user belongs to


<p>🧠 <strong>Key Difference</strong>: NIS uses traditional UNIX/Linux commands and files, while FreeIPA relies on LDAP-backed <code>ipa</code> commands for centralized identity management.</p>
<!--EndFragment --></BODY></HTML>

