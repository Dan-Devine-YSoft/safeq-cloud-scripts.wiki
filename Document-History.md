** This script will only work as expected in a Windows environment due to it utilising Windows Forms-based functionality for the date picker**

In order to utilise this script, it is necessary to first create a local user in your SafeQ Cloud tenancy that has the appropriate access to reporting data.  To create this user, do the following:

1. Log into your SafeQ Cloud tenancy
2. Select 'Roles' and click on 'Add'
3. Name the Role (i.e. 'Reporting') and add the 'ViewReport' permission by selecting it in the left menu and clicking the right arrow.  We recommend only adding this permission so that this user does not have access to any other element of SafeQ Cloud.  An example is in the below screenshot.

![image](https://github.com/user-attachments/assets/376faf26-e118-440d-9227-d93df54d780f)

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
15.  




