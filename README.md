# bulk-adds-users
Bulk ADDS Users

Import-Csv -path C:\UserAccounts.csv -OutVariable Users | Out-Null

New-ADOrganizationalUnit -Name Departments -ErrorAction SilentlyContinue
Add-Type -AssemblyName system.web

foreach ($User in $Users)
{
$firstname = $User.firstname
$lastname = $User.lastname
$email = $User.email
$Department = $User.Department
$username = $firstname + '.' + $lastname.Substring(0,1)
$Password = ConvertTo-SecureString -String ([System.Web.Security.Membership]::GeneratePassword(12,3)) -AsPlainText -Force
$UPN = $username + '@SUP.pri'
$Sam = $username

$OUCheck = Get-ADOrganizationalUnit -Filter "Name -eq '$Department'" -SearchBase "OU=Departments,DC=SUP,DC=pri" -ErrorAction SilentlyContinue

if (!$OUCheck){
New-ADOrganizationalUnit -Name $Department -Path "OU=Departments,DC=SUP,DC=pri"
New-ADOrganizationalUnit -Name "Users" -Path "OU=$Department,OU=Departments,DC=SUP,DC=pri"
New-ADOrganizationalUnit -Name "Computers" -Path "OU=$Department,OU=Departments,DC=SUP,DC=pri"
New-ADOrganizationalUnit -Name "Groups" -Path "OU=$Department,OU=Departments,DC=SUP,DC=pri"
}

New-ADUser -Name $username -GivenName $firstname -Surname $lastname -Department $Department -EmailAddress $email -AccountPassword $Password -UserPrincipalName $UPN -SamAccountName $Sam -Enabled $true -Path "OU=Users,OU=$Department,OU=Departments,DC=SUP,DC=pri"
}
