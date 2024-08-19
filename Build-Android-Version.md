Go to **File** -> **Build Settings** -> **Player Settings** -> **Publishing Settings**
Select the keystore file and enter the password
Select the `Alias` and then enter the password

Go to `Other Settings` in the same panel
Select `IL2CPP` as the `Scripting Backend` under `Configuration` and also ensure that `ARM64` checkbox is enabled

Update the `Bundle Version Code` under `Identification`

Once these settings are configured, you can close that window and click on `Build` under the Player Settings window

Log in to [Google play developer console](https://play.google.com/console/developers)
Create a new release
Upload the `aab` file

Follow the wizard to save the release and submit for review

