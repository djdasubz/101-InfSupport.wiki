## SERVER SIDE AD COMMANDS

Install-WindowsFeature DNS -IncludeManagementTools -Restart
Install-windowsfeature AD-domain-services -Restart
Install-windowsfeature DHCP -IncludeManagementTools -Restart

## CLIENT SIDE AD COMMANDS

add-computer -domainname SS64Dom -restart -OUPath OU=Sales,DC=SS64,DC=com

### Remove-computer

netdom join /d:devgroup.contoso.com mywksta /OU:OU=Dsys,OU=Workstations,DC=devgroup,DC=contoso,DC=com
USER BASED CMD AND POWERSHELL COMMANDS
ADD USER

dsadd user 
“cn=Mike Dan,ou=SouthEmployees,dc=northwindtraders,dc=com”
-mustchpwd yes
-disabled no
-acctexpires never
-pwd C^h3Bdo9#
-memberof cn=janitors,ou=SouthEmployees,dc=northwindtraders,dc=com

New-ADUser
-Name John
-SamAccountName smithj
-DisplayName “Smith, John”
-givenname John
-surname Smith
-Enabled $true
-AccountPassword (ConvertTo-SecureString “MyPassword1!” -AsPlainText -Force)
-ChangePasswordAtLogon $false
-Path “OU=Users,OU=Company,DC=home,DC=local”
-MobilePhone “+1 11 555 5555”
-userprincipalname “smithj@home.local”
-department “IT”
-description “My created user”
-office “HQ”

### MOVE USER

Move-ADObject 
-Identity "CN=Peter Bankov,OU=Accounting,DC=Fabrikam,DC=com"
-TargetPath "OU=Accounting,DC=Europe,DC=Fabrikam,DC=com" 
-TargetServer "server01.europe.fabrikam.com"

Get-ADUser SaraDavis | Move-ADObject
 -TargetPath 'OU=Finance,DC=Fabrikam,Dc=com'

### REMOVE USER

Remove-ADUser 
-Identity "CN=Glen John,OU=Finance,OU=UserAccounts,DC=FABRIKAM,DC=COM"

dsrm -subtree -noprompt OU=Marketing,DC=Contoso,DC=Com
dsrm -noprompt "CN=Mike Danseglio,CN=Users,DC=Contoso,DC=Com"

### MOD USER

Get-ADUser -Identity "DavidChew" | Set-ADUser -Manager "ElisaDaugherty"

dsmod user 
"CN=Don Funk,CN=Users,DC=Contoso,DC=Com" 
	"CN=Denise Smith,CN=Users,DC=Contoso,DC=Com"
-pwd A1b2C3d4
-mustchpwd yes
-disabled yes
