
These instructions will walk you through testing the GMRTTiling package you downloaded in the previous INSTALLATION section following either the MacOS or Windows instructions. Included in these installations is a test survey labeled “TestCruise”. This contains a few GSF files that will be used to make sure the commands and tiling scripts work. Keep in mind that the GMRT_preproc command listed here will not be the exact command you run for all of your surveys. Instead, please refer to a separate manual for further instructions on the GMRT_preproc and other commands. 

## 1. Verify working directory

In Fedora type: 

``` bash
pwd
```
You should receive the following (without brackets) :

```bash
/home/[your username here]
```

To get to the directories and see the subdirectories where you will be working type the following:

``` bash
cd ../../opt/GMRTTiling/
ls
```

You should see the following directories:

``` bash
bin    tiles    work
```
	

A short description of each of these directories:  
> **bin**: contains the necessary commands/scripts that you will be using - you will NOT  be working in this directory 

> **tiles**: contains the necessary .xmls for tiling and a subdirectory called “todo”  

> **todo**: this is where the tiles you create using GMRT\_preproc will be stored - you will be copying files later on from this directory

> **work**: this is where you will be spending most of your time. Contains the directories for each of the surveys you will be working on  


>Type the following:  
  
``` bash   
cd work     
ls  
```    
   You should see the following directory:  

```        
TestCruise  
```         
This will be your test directory that we will practice commands on.   

## 2. Inspect working directory   

>Type the following to get into this directory and then list the contents:

``` bash
cd TestCruise

ls
```    
You should see the following directory

```    
orig
```    

>Type the following to see the contents of orig:

```    
ls orig\*
```    
This will return a list of all the test files you will be working with for example:

```    
orig/0014_20160706_053148_Armstrong.gsf  
orig/0015_20160706_060133_Armstrong.gsf
```    

When working with data, you will be running all your commands from within the survey directory

> Type the following to make sure you are in the correct directory:

```    
pwd
```    
You should see the following: 

```    
/opt/GMRTTiling/work/TestCruise
```    

When working with your own data, the ending TestCruise will be replaced by your survey name (for example: AR59 or FKt240224)

## 3. Prepare the test data

>Now to prepare the .gsf files and create the tiles we will use for viewing the survey type the following:

```bash
GMRT_preproc -e TestCruise -f 121 -N >&preproc.log&
``` 

**For more information on the GMRT_preproc command refer to the manual HERE (to be linked)**

This process should take less than a minute. Hit enter and you will see something like this   
(The numbers will not be exact):    

```    	  
[1] 789
```    
Wait a couple of seconds and then hit enter until you see the following: 

```    
[1]+  Done            GMRT_preproc -e TestCruise -f 121 -N >&preproc.log
```    

>Type the following:  

```bash   
ls   
```        
  
You should see the orig directory and new files produced by the GMRT_preproc command:  

```    
orig   preproc.log   TestCruise.gmrt.log   TestCruise.gmrt.mb   TestCruise.gmrt.mb-1  
```    
   
>Type the following:

```bash
ls orig/*
```    
You should see the ancillary files created by the GMRT_preproc command.  

For example:

```    
orig/0014_20160706_053148_Armstrong.gsf  
orig/0014_20160706_053148_Armstrong.gsf.fbt  
orig/0014_20160706_053148_Armstrong.gsf.fnv  
orig/0014_20160706_053148_Armstrong.gsf.inf  
orig/0014_20160706_053148_Armstrong.gsf.par  
orig/0014_20160706_053148_Armstrong.gsf.resf
```    

## 4. Tile Download

Now that we know our command has created the necessary files - we want to pull the tiles it created. First you will need to determine a location on your local device that you want to output the files to. Create a folder that you know the location of and will use for the rest of your surveys. We suggest to create a folder on your Desktop called “Working_Surveys”. Then copy the full filepath of the directory into a text document. For this example:  
     
   “C:\Users\FDC-L\OneDrive\Desktop\Working_Surveys"   
     
In order for Fedora to read the filepath, you need to switch the direction of the “\” to be forward “/”, remove the “:”, and change the “C” to “c”  
     
   “c/Users/FDC-L/OneDrive/Desktop/Working_Surveys"   
     
Using the new directory and filepath that you have, you will type the following to copy the tiles from the todo directory into your local file. Make sure you have a space “     “ between the two file paths, do not hit enter between the  /opt/../../ and /mnt/../../  
 
```         
cp \-r  /opt/GMRTTiling/tiles/cruises/todo/TestCruise/ *SPACE NOT ENTER* /mnt/c/Users/FDC-L/OneDrive/Desktop/Working_Surveys  
```         

Check to make sure the correct folder and files have been downloaded to your device. You should see a folder titled “TestCruise” in the directory you listed above and the contents within “TestCruise” should be the following:


	
<img width="500" alt="directory image" src="https://github.com/user-attachments/assets/62ca73e2-ec80-44a7-ab10-77adc1dfdd41" />


Congratulations! You have successfully created and exported the tiles for your survey. For visualization in GeoMapApp, refer to the instructions here [Visualizing Tiles in GeoMapApp](https://github.com/gmrt-org/GMRT-Tiler/wiki/Visualizing-Tiles-in-GeoMapApp).