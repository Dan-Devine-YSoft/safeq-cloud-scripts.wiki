** This script will only work as expected in a Windows environment due to it utilising Windows Forms-based functionality for the date picker**

In order to utilise this script, it is necessary to first create a local user in your SafeQ Cloud tenancy that has the appropriate access to reporting data.  To create this user, do the following:

1. Log into your SafeQ Cloud tenancy
2. Select 'Roles' and click on 'Add'
3. Name the Role (i.e. 'Reporting') and add the 'ViewReport' permission by selecting it in the left menu and clicking the right arrow.  We recommend only adding this permission so that this user does not have access to any other element of SafeQ Cloud.  An example is in the below screenshot.

![image](https://github.com/user-attachments/assets/7a0bbc95-cfd9-418f-b794-b8afff88f4cf)

4. Select 'Users', ensure 'Local provider' is selected in the dropdown at the top and click 'add' to add a new user
5. Enter a username and password.  We suggest 'reporting' for the username and ensuring a complex password is used.  Keep the password handy as you'll need to enter this when using the script
6. Select 'Access Control' and click on 'Add'
7. Ensure 'Local provider' is selected in the dropdown at the top, then select 'Reporting' (or the name you chose) from the security role dropdown
8. Enter 'reporting' in the 'User or group name' field and click search
9. Select the 'reporting' user from the list and click save
10. Select 'Security' and click on 'API access keys'
11. Click 'add' and enter a name (eg Reporting)
12. Copy the API key value and keep it handy as you'll need to enter this when using the script
13. Configure the API key as per the following screenshots:

![image](https://github.com/user-attachments/assets/6b6129fc-1d1c-4792-a373-d1f647e9f060)

![image](https://github.com/user-attachments/assets/4ff0551d-a2b6-41ca-90d4-1f0c6eb1c1f4)

14. You are now ready to run the script.  The script will prompt you for any details required. When the date picker calendar appears, select the start date for your report and click ok.  Then select the end date for your report and click ok.
15. By default, the script will output all data to `document_history.csv`, in addition to creating two more files, `document_history.log` and `document_history.cfg` - these values can be changed by editing the script, they appear towards the top of the script
16. You only need to enter your domain, api key, username and password once.  They will be stored within the document_history.cfg file for subsequent runs of the script

## Changing script configuration

The values for domain and username can be edited directly in the configuration file.  Alternatively, delete the configuration file and the script will prompt you for the values once more.

## Security information

* This script will store the password and the API key provided in the .cfg file - it uses Powershell's ConvertTo-SecureString cmdlet to enhance security.
* As this API access is 'on demand', there should be no concern with enabling 'allow untrusted endpoints' in the api key settings.  A proper token-based user authentication is still required, in addition to having the api key in the first place.  The user in use should be limited to 'ViewReport' access, which only allows read access to reporting data
* This script is not signed, thus you may need to leverage the Set-ExecutionPolicy cmdlet in Powershell to enable running of this script.  You can examine all of the contents of the script if you have any concerns




