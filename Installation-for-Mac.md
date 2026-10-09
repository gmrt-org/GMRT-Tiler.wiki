These instructions will walk you through installing the GMRTTiling package on a Mac. This is necessary in order to process and visualize bathymetric surveys following the workflow the GMRT Team at the Lamont Doherty Earth Observatory of Columbia University uses

## 1. Download Dependencies
These instructions require the use of MacPorts. If you do not have MacPorts installed on your device, download the appropriate installer for your operating system from here:  
   [MacPorts Install](https://www.macports.org/install.php)  
     
## 2. Launch Terminal
Once MacPorts is installed, open your terminal (you can search for it in your launchpad)

<img width="400" alt="Terminal in launchpad" src="https://github.com/user-attachments/assets/007b041e-9801-45d8-8837-861de5dc857d" />

## 3. Run download commands
Run the following commands sequentially in your terminal
> To download the gmrttiling build script:  

``` powershell  
curl -fL -o build_gmrttiling_mac.sh \ 
https://api.marine-geo.org/files/build_gmrttiling_mac.sh
```

> To make the script executable:  

``` powershell  
chmod u+x build_gmrttiling_mac.sh  
```   
 
> To run the GMRTTiling build script: 

``` powershell 
./build_gmrttiling_mac.sh
```
<br><br>
You will see the following output to your terminal followed by a prompt for a password. This is the password used to unlock your Mac device.
> Type in your password in and hit “enter”  

<img width="700" alt="password prompt" src="https://github.com/user-attachments/assets/087ce587-f2a2-40cd-a0a6-3044dc2f972b" />

<br><br>

The install will take a couple minutes to complete. When it is finished your terminal will output the following. 

>Follow the instructions below by either restarting your terminal
<img width="700" alt="finished script" src="https://github.com/user-attachments/assets/9ee464af-7306-42b8-988f-9ae93ca2bbb4" />

>Or running the following command
``` powershell 
source ~/.zshrc
```

     
## 4. Test the dependencies downloaded correctly, 

>Run the following in Terminal:

``` bash
xclock
```
You might get this warning:

```
Warning: Missing charsets in String to FontSet conversion
```

That is okay. As long as you see the following pop up on your screen!  
	  
<img width="300" alt="clock image" src="https://github.com/user-attachments/assets/1a787414-2dca-4cd4-a946-d73dc12b1d76" />


## DONE! 

You can now close the terminal window or begin the next section under [Testing the Installation](https://github.com/gmrt-org/GMRT-Tiler/wiki/Testing-the-Installation).