For Windows, Plug requires the Linux subsystem to build.
Reference: https://docs.microsoft.com/en-us/windows/wsl/

# Enable Linux Subsystem
## 1. Open your Windows PowerShell (you may need to run using Administrator Privilege), run this command:

```Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux```


## 2. Go to Microsoft Store and search for “Linux”, then select “Ubuntu”. Click Install
## 3. Once the installation is complete, click “Launch” to start Ubuntu Linux system. 
Ubuntu will finish installing after a while and prompt you to create a new Username and Password.

Now you should be able to use Ubuntu via the CLI. To access your HDD, use 

```_$cd /mnt/<drive letter>/<path>_```

Note: To be able to “paste” commands into your Ubunto shell, right-click on the Windows border to open up a menu, select “Properties”, and tick “Use Ctrl+Shift+C/V as Copy/Paste”.
Selecting “Quick Edit Mode” allows you to paste by right-clicking the console window.

## 4. Update the native package manager:

```_sudo apt update_```

## 5. Install required tool-chain for Linux:

```_sudo apt install -y cmake pkg-config libssl-dev git gcc build-essential clang libclang-dev_```

Now your Linux is ready to install Rust.