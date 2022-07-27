# Introduction

Auto Logon enables you to easily configure Windows’ built-in autologon mechanism. 
Instead of waiting for a user to enter their name and password, Windows uses the credentials you enter with Auto Logon, which are encrypted in the Registry, to log on the specified user automatically.

[!WARNING] Although the password is encrypted in the registry as an LSA secret, a user with administrative rights can easily retrieve and decrypt it. (For more information see [Protecting the Automatic Logon Password](https://docs.microsoft.com/en-us/windows/win32/secauthn/protecting-the-automatic-logon-password/) )

Auto Logon is easy enough to use. Fill in the dialog, and hit Enable. The next time the system starts, Windows will try to use the entered credentials to log on the user at the console. Note that Auto Logon does verify the submitted credentials however it does NOT verify that the specified user account is allowed to log on to the computer.

# Auto Logon Status

The banner at the top of the dialog highlights the status of auto logon.

Either it is on, 

![image](https://user-images.githubusercontent.com/1483954/181160142-000f965c-6d7c-440a-b1b0-25922a541f45.png)

or it is off.

![image](https://user-images.githubusercontent.com/1483954/181159943-2d0d8a3e-8fab-417c-b0f8-feb043645ebb.png)


# Enable Auto Logon

![image](https://user-images.githubusercontent.com/1483954/181160332-b3c09c23-5dd8-42ab-a21e-e841546492f8.png)

Fill in the User Name, Domain (leave as default) and password,  
The "Default" button fetches current user name or domain name if you need a hint.

hit "Enable".
A prompt will be displayed to ask for administrator permission. Hit "Yes" to make the changes.



Now the dialog will display auto logon is enabled.


# Disable Auto Logon

To turn off auto-logon, hit "Disable". Also, if the shift key is held down before the system performs an autologon, the autologon will be disabled for that logon.



