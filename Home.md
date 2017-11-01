Welcome to the Smart-thumbnail-creator wiki!
Thumbnail creation:

•	Scripting language used: python 3.6
•	command line: prefer “Anaconda” python command line with "open as Administrator"

Script will convert any image to standard size(300x300)
there are 5 types of Scripts :

1.Script finalCombine.py:

this script can recognize if there are any human faces in the picture or not

> if a face is found:
   it crops the image to (300x300) without cutting the face part of the image while maintaining the position of the face in the picture. 
e.g
                            




> if no face found:
   it resizes the image to (300x300) without cropping any part of the image with a white-boundry of 10-pixels around the picture so that no part of logo or any picture get cuts while making a round crop for the App.

        


         


2.Script general_crop.py:

  this script will convert the picture to (300x300) while keeping the proposition to its best around the center of the picture, but some part of image will get cropped.(no white boundaries)
Good when we don’t care if some part of pic gets cropped!

          

3.Script only_faces.py:
  when we know all pictures contains human faces, it will have more speed than the finalCombine.py
  the script will resize image to (300x300) without cutting any part of face in the image and keeping the position of the face at the same proportion of the original image. results are same as finalCombine.py
                                       

4.Script only_logos.py

  when we know all pictures have logos in it, it will have more speed than the finalCombine.py
  t resize the image to (300x300) without cropping any part of the image with a white-boundary of 10-pixels around the picture so that no part of logo get cuts while making a round crop for the App.
       
5. svgcrop.py

this script is only for .svg file, works like general_crop.py. It generates 300x300 thumbnail in .png format with transparent background. if the file is not a .svg file it will skip it. 

Instruction to run these scripts from command line:

STEP 1: install pip for PYTHON

       If you have Python 2 >=2.7.9 or Python 3 >=3.4 installed from python.org, you will already have pip and setuptools, but will need to upgrade to the latest version:

On Linux or macOS:
“pip install -U pip setuptools”
On Windows:
“python -m pip install -U pip setuptools”

STEP 2: install ANACONDA ENV FOR PYTHON VIRTUAL ENVIRONMENT.

 Download Anaconda for python 3.6 for your respective OS from this link:
https://www.anaconda.com/download/
Select the default options when prompted during the installation of Anaconda.


>> open Anaconda command prompt with “Run as Administrator”
Check if conda is set up successfully by typing “conda update anaconda” which should update conda to latest version if its installed successfully, or by checking conda info by typing ”conda info”

 




Conda info on my PC:
 

STEP 4:  Download, Install and set up OpenCV2 
Now OpenCV mostly have scripts in only python 2 versions, here 2.7 to be specific, so we need to have python 3.6(for other processing) and python 2.7(for running OpenCV2), that’s why we are using Anaconda.

Download Opencv package from here:
i.Download OpenCV 3.1 for python “Wheel file” for your respective OS  
http://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv
then run pip install [filename]. Then the instruction import cv2 should work in your Python 3.x interpreter.

ii. https://sourceforge.net/projects/opencvlibrary/files/
extract it and save somewhere in C Drive.

>> Copy and Paste the “cv2.pyd” file from python directory, 
in my case:
C:\playground\opencv\build\python\2.7\x64
 to the Anaconda\Lib\Site-packages directory
In mycase:
C:\Users\VISH\Anaconda3\Lib\site-packages

Test if its working by typing 
“ import cv2
print cv2.__version__”
Good luck!!

>>If its running we got Opencv working with anaconda!! Great!!

STEP 5: Download “Haarcascade files” to the right directory.
>>> download attached “Haarcascade files” (there are 3 of them).
Save these files in Dir: “C:\playground\opencv\haarcascades”   
If “haarcascades” folder is not there make a new one with this Exact name.
..Done with Open CV set up now.!!

Step 6:
Install all required dependencies and packages:
Open Anaconda command prompt as admin,
Install all these:
Pip install cv2
Pip install math
Pip install glob
Pip install pil  
Pip install pillow (very imp)
Pip install numpy
Pip install wheel
Pip install progressbar
Pip install image
Pip install imageOps
Pip install Django
Pip install pandas
Pip install svglib
(hope I’m not missing out anything, if something is missed it will show error: ”module : ”module name” not found” so we can install it later!)

Done here with installing dependencies!!

STEP 6:
Download all 4  Script files
1>	Make a folder for each of them and save them in those folders.
2>	Also, save “Haarcascade files” (3 files) in all these folders.
3>	Save respective Python Script file in the folders.
4>	Now, put some test images in these folders/ any format of image(not gif).



Set up is done, now lets do some test:
from the Anaconda prompt:  go to our image folder’s directory.
And run the python script file : “ python general_crop.py” or whatever script we are using.
The script will run and we can also see the progress in the prompt. It will also list all the files that weren’t able to get resized if any.
 

>> This should create (300x300) thumbnails of all the image files in the folder and save all these thumbnails of “.PNG” format in a new folder named ”resized” inside our image folder.


The Scripts can be modified as per our needs. 




