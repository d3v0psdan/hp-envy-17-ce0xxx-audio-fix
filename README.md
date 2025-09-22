# HP ENVY 17-ce0xxx Audio Fix (Bang & Olufsen Speakers)

This guide provides a simple, step-by-step process to resolve audio issues on the HP ENVY 17-ce0xxx laptop.

## Steps to Fix Audio

1. **Download the Realtek Audio Driver**
   - Obtain the driver by [clicking here](https://ftp.hp.com/pub/softpaq/sp145001-145500/sp145324.exe): `sp145324.exe`.
      - For your peace of mind: [review virus total scan](https://www.virustotal.com/gui/file/4541155ea2f3b5f362417119c7257c8d5437b4815f2af1444f5ea81691d0eb12) 

2. **Install the Driver**
   - Run `sp145324.exe` and follow the on-screen instructions to install the driver.
      - After the installer begins copying files, it will minimize itself, leaving only a command prompt window visible. A few minutes later, a system notification will appear, prompting you to restart your computer to complete the installation.    

3. **Restart Your Laptop**
   - After installation, restart your laptop to apply the changes.
     - NOTE: `If the red "X" remains on the speaker icon and audio is still not working, please rerun the installer following the same steps as before. After the installation completes, your audio should function correctly.` 

4. **Verify Audio Settings in Device Manager**
   - Press `Win + X` and select **Device Manager**.
   - Expand **Sound, video and game controllers**.
   - **Ensure the following devices are listed:**
     - `Intel(R) Display Audio`
     - `Intel® Smart Sound Technology (Intel® SST)`
     - `Realtek® Audio`

5. **Test Audio**
   - Play audio to confirm functionality.

## Troubleshooting Tips

- **No Audio Device Found**: If you see "No audio device is installed," check the following:
  - Ensure the **Intel Smart Sound Technology (SST)** driver is installed.
  - Manually install the **High Definition Audio Device** driver:
    - In Device Manager, right-click the unknown audio device under **Other Devices**.
    - Select **Update driver** → **Browse my computer for drivers** → **Let me pick from a list**.
    - Choose **High Definition Audio Device** and install it.
  - Run the Windows Audio Troubleshooter: Go to **Settings** → **System** → **Troubleshoot** → **Other troubleshooters** → **Playing Audio**.

- **Driver Installation Loop**: If the driver installation fails or loops:
  - Uninstall the existing Realtek driver:
    - In Device Manager, right-click **Realtek Audio** under **Sound, video and game controllers**.
    - Select **Uninstall device** and check **Delete the driver software for this device**.
  - Do not restart immediately. Instead, run the `sp145324.exe` installer and follow the prompts.
  - Restart your laptop after installation.

## Additional Notes

- **Driver Updates**: Regularly check for driver updates on the [HP Support website](https://support.hp.com/drivers).
