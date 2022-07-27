# Introduction

Auto Logon enables you to easily configure Windows’ built-in autologon mechanism. 
Instead of waiting for a user to enter their name and password, Windows uses the credentials you enter with Auto Logon, which are encrypted in the Registry, to log on the specified user automatically.

[!WARNING] Although the password is encrypted in the registry as an LSA secret, a user with administrative rights can easily retrieve and decrypt it. (For more information see [Protecting the Automatic Logon Password](https://docs.microsoft.com/en-us/windows/win32/secauthn/protecting-the-automatic-logon-password/) )

Auto Logon is easy enough to use. Fill in the dialog, and hit Enable. The next time the system starts, Windows will try to use the entered credentials to log on the user at the console. Note that Auto Logon does verify the submitted credentials however it does NOT verify that the specified user account is allowed to log on to the computer.

# Auto Logon Status

![image](https://user-images.githubusercontent.com/1483954/181159584-7de2b4af-02a5-4bb9-a6dd-d732be7cdfe0.png)

The banner at the top of the dialog shows the status of auto logon.


# Enable Auto Logon

