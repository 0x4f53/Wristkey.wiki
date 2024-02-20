## Adding items

Wristkey supports importing data from multiple sources (such as Bitwarden, andOTP and Aegis). With Bitwarden, a JSON file is parsed and the ```totp``` field is extracted from each account. For website QR codes, the QR Code is scanned and the resulting `otpauth://` URL is parsed.

#### Transferring data

If your watch is paired to an Android phone, you can use a third-party Wear OS file manager like [myWear File Explorer](https://play.google.com/store/apps/details?id=com.mrs.wear_file_explorer) or [Nav Explorer](https://play.google.com/store/apps/details?id=com.turndapage.navexplorer) to transfer PNG / JSON files from your phone's storage to your watch.

If your device has a camera, you can just use that to scan for QR codes.

##### From your phone

If you're using Wristkey on a non-Wear OS Android device (such as an Android phone or an unknown Android smartwatch), you can browse for files on your device locally using the file picker. You can use it as a standalone app on your phone too this way.

If you want to transfer data from your phone to your watch, make sure both devices are on the same Wi-Fi network. Then follow the following steps:

Open the 

##### From your computer via ADB

1. Enable ADB Debugging on your watch by going to Settings → System → About and tapping 'Build Number' 7 times.

2. Go back and tap on Developer Settings, then scroll down and enable "ADB Debugging".

3. Make sure Wristkey has storage permissions. On your watch, go to Settings → Apps & notifications → App info → Wristkey → Permissions and enable 'Storage'.

###### ADB over USB

1. Connect your watch to your computer via USB. When prompted on watch, tap 'Always allow from this computer'.

###### ADB over Wi-Fi

1. Make sure both devices are on the same Wi-Fi network. Enable "ADB over Wi-Fi" on your watch by going to Settings → System → About and tapping 'Build Number' 7 times.

2. Connect your Android phone / tablet to your computer via USB. Then open a new terminal and run the following commands

    ```
    adb connect <device ip>:5555
    ```

###### ADB over Bluetooth

1. Enable Bluetooth Debugging on your watch in Developer Options.

2. Now on your Android phone / tablet, open the Wear OS app and tap the top right mennu button and tap on 'Settings'.

3. Enable 'Debugging over Bluetooth'. You’ll should see

    ```
    Host: disconnected
    Target: connected
    ```

4. Connect your Android phone / tablet to your computer via USB. Then open a new terminal and run the following commands

    ```
    adb forward tcp:4444 localabstract:/adb-hub
    adb connect localhost:4444
    ```
5. On your phone, the Wear OS app should display

    ```
    Host: connected
    Target: connected
    ```
