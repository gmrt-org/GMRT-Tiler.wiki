# INSTALLATION

These instructions will walk you through installing the GMRTTiling package on the FedoraLinux virtual machine. This is necessary in order to process and visualize bathymetric surveys following the workflow the GMRT Team at the Lamont Doherty Earth Observatory of Columbia University uses.

## 1. Open Powershell as an administrator  
Press the Windows Key, type “PowerShell”, and click “Run as administrator”

  <img src="https://github.com/user-attachments/assets/b9fdc243-f79b-4fa9-810e-8cfdca53cbf8" alt="Opening PowerShell as administrator" width="500">

## 2. Install wsl and the Fedora distribution  
> In Powershell, run the following:

```powershell
wsl --update
wsl --install -d FedoraLinux-43
```


Create a user name when prompted (This will be for Ubuntu, which we won’t be using)


This should bring up the Fedora prompt. 

>Add a password to your user account with:

``` bash
  sudo passwd [your username here]
```

**NOTE: ensure this is a password you will remember. You will potentially be prompted for it during the build process.**


  

## 3. Update dnf packages:  
>In the Fedora prompt, run:

``` bash
  sudo dnf upgrade -y
```

## 4. Install GMRTTiling:  
Ensure you are in your home directory. 

>In the Fedora prompt, run:

``` bash
  cd \~

  curl -fL -o build_gmrttiling_fedora.sh \

  https://api.marine-geo.org/files/build_gmrttiling_fedora.sh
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

``` powershell
wsl --shutdown
```

Close Powershell and restart your computer

>To reopen WSL/GMRTTiler after your computer restarts
  >* From the Start Menu (Windows GUI), press the Windows key  
  >* Type “Fedora”  
  >* Click “Fedora Linux 43”  
  >* This opens a new WSL terminal session

<img width="500" alt="Reopen Fedora" src="https://github.com/user-attachments/assets/3abdf9b9-026e-4b5c-913b-a4a7777d9a9b" />


## 6. Test the dependencies downloaded correctly, 

>Run the following in Fedora:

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

You can now close the terminal window or begin the next section under TESTING .

 


# TESTING

**TESTING:**

These instructions will walk you through testing the GMRTTiling package you downloaded in the previous INSTALLATION section. Included in this installation is a test survey labeled “TestCruise”. This contains a few GSF files that will be used to make sure the commands and tiling scripts work. Keep in mind that the GMRT_preproc command listed here will not be the exact command you run for all of your surveys. Instead, please refer to a separate manual for further instructions on the GMRT_preproc and other commands. 

## 1. In Fedora type: 

``` bash
pwd
```
You should receive the following (but with your username instead of young17):

```bash
/home/young17
```

## 2. To get to the directories and see the subdirectories where you will be working type the following:

``` bash
cd ../../opt/GMRTTiling/
ls
```
You should see the following directories:

``` bash
bin	tiles	  work
```
	

| A short description of each of these directories:  bin: contains the necessary commands/scripts that you will be using \- you will NOT  be working in this directory tiles: contains the necessary .xmls for tiling and a subdirectory called “todo”  todo: this is where the tiles you create using GMRT\_preproc will be stored \- you will be copying files later on from this directory  work: this is where you will be spending most of your time. Contains the directories for each of the surveys you will be working on  |
| :---- |

3. Type the following:  
     
   cd work  
     
   ls  
     
   You should see the following directory:  
     
   TestCruise  
     
   This will be your test directory that we will practice commands on.   
     
4. Type the following to get into this directory and then list the contents:

	cd TestCruise

	ls

	You should see the following directory

	orig

	Type the following to see the contents of orig:

	ls orig/\*

	This will return a list of all the test files you will be working with for example:

	orig/0014\_20160706\_053148\_Armstrong.gsf  
	orig/0015\_20160706\_060133\_Armstrong.gsf

5. When working with data, you will be running all your commands from within the survey directory, so type the following to make sure you are in the correct directory:

	pwd

	You should see the following: 

/opt/GMRTTiling/work/TestCruise

When working with your own data, the ending TestCruise will be replaced by your survey name (for example: AR59 or FKt240224)

6. Now to prepare the .gsf files and create the tiles we will use for viewing the survey type the following:

	GMRT\_preproc \-e TestCruise \-f 121 \-N \>\&preproc.log&

	For more information on the GMRT\_preproc command refer to the manual HERE

	This process should take less than a minute. Hit enter and you will see something like this   
(The numbers will not be exact):    
	  
	\[1\] 789

	Wait a couple of seconds and then hit enter until you see the following: 

	\[1\]+  Done            GMRT\_preproc \-e TestCruise \-f 121 \-N \>\&preproc.log

7. Type the following:  
     
   ls   
     
   You should see the orig directory and new files produced by the GMRT\_preproc command:  
     
   orig   preproc.log   TestCruise.gmrt.log   TestCruise.gmrt.mb   TestCruise.gmrt.mb-1  
     
8. Type the following:

	ls orig/\*

	You should see the ancillary files created by the GMRT\_preproc command.  
	For example:

	orig/0014\_20160706\_053148\_Armstrong.gsf  
orig/0014\_20160706\_053148\_Armstrong.gsf.fbt  
orig/0014\_20160706\_053148\_Armstrong.gsf.fnv  
orig/0014\_20160706\_053148\_Armstrong.gsf.inf  
orig/0014\_20160706\_053148\_Armstrong.gsf.par  
orig/0014\_20160706\_053148\_Armstrong.gsf.resf

9. Now that we know our command has created the necessary files \- we want to pull the tiles it created. First you will need to determine a location on your local device that you want to output the files to. Create a folder that you know the location of and will use for the rest of your surveys. I chose to create a folder on my Desktop called “Working\_Surveys”. I copied the full filepath of my survey into a text document. For this example:  
     
   “C:\\Users\\FDC-L\\OneDrive\\Desktop\\Working\_Surveys"   
     
   In order for Fedora to read the filepath, you need to switch the direction of the “\\” to be forward “/”, remove the “:”, and change the “C” to “c”  
     
   “c/Users/FDC-L/OneDrive/Desktop/Working\_Surveys"   
     
10. Using the new directory and filepath that you have, you will type the following to copy the tiles from the todo directory into your local file. Make sure you have a space “     “ between the two file paths, do not hit enter between the  /opt/../../ and /mnt/../../  
      
    cp \-r  /opt/GMRTTiling/tiles/cruises/todo/TestCruise/	\*SPACE NOT ENTER\* /mnt/c/Users/FDC-L/OneDrive/Desktop/Working\_Surveys  
      
11. Check to make sure the correct folder and files have been downloaded to your device. You should see a folder titled “TestCruise” in the directory you listed above and the contents within “TestCruise” should be the following:

	![][image4]

Congratulations\! You have successfully created and exported the tiles for your survey. For visualization in GeoMapApp, refer to the VISUALIZE tab

# VISUALIZE

**VISUALIZING IN GeoMapApp:**

These instructions will walk you through loading the tiles for the TestCruise into GeoMapApp. You created and downloaded the tiles for TestCruise in the previous TESTING tab. Loading and visualizing the tiles in GeoMapApp is a necessary step in the processing/quality control workflow of the GMRT Team. 

1. If you do not have GeoMapApp downloaded, follow the download instructions here for your device located on the left hand side of the website under “Download Links”:  
     
   [https://www.geomapapp.org/](https://www.geomapapp.org/)

2. Once you have GeoMapApp downloaded, open the application

   

3. Click from the toolbar “File” and select “Preferences”![][image5]  
     
4. This will open a pop up. Originally it will be open to “Map Border”. Select the choice of “GMRT Tiles”   
   ![][image6]  
     
5. Select “Load cruise tiles from your computer”  
     
6. Navigate to where you downloaded the folder for your survey and click “Choose”. In this example I am using images from a previous   
     
   ![][image7]  
     
7. It will show this pop up. Leave it on production. Select “Okay”. ![][image8]  
     
8. Select “Yes”  
   ![][image9]  
     
9. This will load your survey – See the red bounding box indicating the extent of your test survey  
   ![][image10]  
     
   Congratulations\! You have successfully loaded your survey into GeoMapApp. For further instructions on using GeoMapApp and performing quality control please refer to a separate manual. 
