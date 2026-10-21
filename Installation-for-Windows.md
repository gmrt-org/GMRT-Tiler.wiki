
These instructions will walk you through installing the GMRTTiling package on the FedoraLinux virtual machine. This is necessary in order to process and visualize bathymetric surveys following the workflow used by the GMRT Team at the Lamont Doherty Earth Observatory of Columbia University.

## 1. Open Powershell as an administrator  
Press the Windows Key, type “PowerShell”, and click “Run as administrator”

  <img src="https://github.com/user-attachments/assets/3abdf9b9-026e-4b5c-913b-a4a7777d9a9b" alt="Opening PowerShell as administrator" width="500">

## 2. Install wsl and the Fedora distribution  
> In Powershell, run the following:

```powershell
wsl --update
```

This will ensure you have the latest version of wsl. It should take some time and run several update. If the script ends quickly saying that –update is an invalid command line option or just returns a list of possible options in lieu of installing anything, you will first need to run:

```powershell
wsl --install
```
This will do a full installation of wsl. Try running wsl --update again once this is done to verify wsl is up to date.

Next, run the following command to ensure that WSL is enabled in Windows:

```powershell
(Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux).State
```

If (and only if) this command returns “Disabled” then run:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -All
```

When prompted, type "Y" to restart your computer. Once your computer has restarted, run PowerShell as an administrator again. You can start from here once you have a PowerShell terminal open.

```
wsl --install -d FedoraLinux-43
```

This should bring up the Fedora prompt. 

>Add a password to your user account with:

```bash
  sudo passwd [your username here]
```

**NOTE: ensure this is a password you will remember. You will potentially be prompted for it during the build process.**


  

## 3. Update dnf packages:  
>In the Fedora prompt, run:

```bash
  sudo dnf upgrade -y
```

## 4. Install GMRTTiling:  
Ensure you are in your home directory. 

>In the Fedora prompt, run:

```bash
  cd ~
```

This just ensures you are in your home directory. Then run:

```bash
  curl -fL -o build_gmrttiling_fedora.sh https://api.marine-geo.org/files/build_gmrttiling_fedora.sh
```

>Then run:

```bash
  bash build_gmrttiling_fedora.sh
```

>Finally, when prompted, run:

```bash
  source ~/.bashrc
```

## 5. Install necessary dependencies for visualizing MB-System  
>In Fedora, run: 

``` bash
  sudo dnf install motif xorg-x11-fonts-* xlsfonts xclock
```

Once this is done running, exit Fedora (click X on upper right hand corner)

>Open Powershell, and run: 

```powershell
wsl --shutdown
```

Close Powershell and restart your computer

>To reopen WSL/GMRTTiler after your computer restarts
  >* From the Start Menu (Windows GUI), press the Windows key  
  >* Type “Fedora”  
  >* Click “Fedora Linux 43”  
  >* This opens a new WSL terminal session

<img width="500" alt="Reopen Fedora" src="https://github.com/user-attachments/assets/b9fdc243-f79b-4fa9-810e-8cfdca53cbf8" />


## 6. Test the dependencies downloaded correctly, 

>Run the following in Fedora:

```bash
xclock
```
You might get this warning:

```
Warning: Missing charsets in String to FontSet conversion
```

That is okay as long as you see something similar to the following pop up on your screen:  
	  
<img width="300" alt="clock image" src="https://github.com/user-attachments/assets/1a787414-2dca-4cd4-a946-d73dc12b1d76" />


## DONE! 

You can now close the terminal window or begin the next section under [Testing the Installation](https://github.com/gmrt-org/GMRT-Tiler/wiki/Testing-the-Installation).
