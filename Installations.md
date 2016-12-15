
## For VTK
cmake -D BUILD_EXAMPLES:BOOL=ON -DBUILD_SHARED_LIBS:BOOL= ON -DBUILD_TESTING:BOOL= ON -DCMAKE_BUILD_TYPE = Release -DCMAKE_INSTALL_PREFIX = /VTK-7.0.0/build  
http://stackoverflow.com/questions/23559925/how-do-i-use-install-viz-in-opencv  
http://stackoverflow.com/questions/31170869/cmake-cant-find-open-gl-for-vtk-in-ubuntu  
http://answers.opencv.org/question/32502/opencv-249-viz-module-not-there/  

Problems:  
1. Requested modules not available:vtkRenderingOpenGL (add 2 in vtk7. it's not needed for <vtk6)  
https://github.com/opencv/opencv/issues/6180  
2. Problem with libvtkcommoncore   
http://stackoverflow.com/questions/39003941/vtk-install-error-cannot-find-libvtkcommoncore-6-3-so-1  


## For OpenCV
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D BUILD_PYTHON_SUPPORT=ON –D WITH_VTK=ON -D VTK_DIR = /path-to-vtk-build-directory/ -D OPENCV_EXTRA_MODULES_PATH=/opencv_contrib/modules -D BUILD_EXAMPLES=ON ..  

http://www.pyimagesearch.com/2015/06/22/install-opencv-3-0-and-python-2-7-on-ubuntu/  



## Easiest and fastest way to install OpenCV  
sudo apt-get install libopencv-dev python-opencv  
http://milq.github.io/install-opencv-ubuntu-debian/  

Also consider installing these:  
Build-essential
Libopencv-dev
Libsdl1.2-dev  


## OpenCV is in:  
pkg-config --cflags opencv  
pkg-config --libs opencv  
  
## Kinect Libfreenect  
http://www.askaswiss.com/2016/01/how-to-install-opencv-3-1-python-ubuntu-14-04.html  
http://cyberalaska.cs.uaf.edu/blogs/archives/268  

  
  
WA:  
https://github.com/opencv/opencv_contrib/issues/618  
https://github.com/opencv/opencv/issues/6016  

