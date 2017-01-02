## SfM Instructions  
Here: http://docs.opencv.org/3.1.0/db/db8/tutorial_sfm_installation.html  

Requirements:  
- Eigen 3.2.2 or later. Required  
- GLog 0.3.1 or later. Required  
- GFlags. Required  
- Ceres Solver  

*Notice versions required!*  
  
## Install Eigen, GLog, GFlags with apt-get  
> sudo apt-get install libeigen3-dev libgflags-dev libgoogle-glog-dev
    
## Eigen Library  
Main Page: http://eigen.tuxfamily.org/index.php?title=Main_Page  
Other versions source code: https://bitbucket.org/eigen/eigen/downloads?tab=tags    
  
I had to download and compile eigen 3.2.8 because apt-get always installed 3.2.0 (and sfm needs at least 3.2.2)  
  
Eigen Installation Commands & Build the library:  
> cd ~/Downloads  
> tar xzf eigen-eigen-5097c01bcdc4.tar.bz2  
> cd eigen-eigen-5097c01bcdc4  
> mkdir build  
> cd build  
> cmake ..  
> sudo make install  
  
Based (just a little) on this link and own experiences: http://askubuntu.com/questions/250001/how-do-i-install-eigen2  
Anyway, I installed Eigen following the INSTALL instructions in the folder.  

Compile using eigen library: g++ -std=c++11 -I/usr/include/eigen3 first_eigen.cpp -o my_exec  
http://askubuntu.com/questions/491067/eigen-installation-seemed-to-work-but-i-still-cant-make-eigen-work    
  
  
## Glog Compile  
Useful link: http://yulearning.blogspot.mx/2015/01/caffe-deep-learning-framework.html   

Download the latest release from: https://github.com/google/glog/releases  
> tar zxvf glog-0.3.4.tar.gz  
> cd glog-0.3.4  
> ./configure  
> make  
> sudo make install  
  
  
## GFlags  

## Ceres-solver Library  
https://github.com/ceres-solver/ceres-solver  

  
cmake -D CMAKE_BUILD_TYPE=RELEASE -D WITH_TBB=ON -D WITH_V4L=ON -D WITH_EIGEN=ON -D WITH_IPP=ON -D ENABLE_AVX=ON -D INSTALL_C_EXAMPLES=OFF -D INSTALL_PYTHON_EXAMPLES=ON -D WITH_QT=OFF -D WITH_OPENGL=ON -D WITH_OPENCL=ON -D OPENCV_EXTRA_MODULES_PATH=/home/marcela/opencv_contrib/modules -D WITH_VTK=ON -D VTK_DIR=/home/marcela/VTK/build/ -D BUILD_SHARED_LIBS=OFF -D WITH_CUDA=OFF -D BUILD_TIFF=ON -D BUILD_opencv_java=OFF  -D BUILD_TESTS=OFF -D BUILD_PERF_TESTS=OFF -D CMAKE_CXX_FLAGS="-std=c++11" -DCERES_FOUND=1 -D CMAKE_INSTALL_PREFIX=/usr/local -D BUILD_EXAMPLES=OFF ..


Commands to install ceres:   
> git clone https://ceres-solver.googlesource.com/ceres-solver  
> cd ceres-solver  
> mkdir build && cd build  
> cmake ..  
> make -j4   
> make test  
> sudo make install    
  
Following these instructions ceres and eigen3 are installed in /usr/local/include  
  
## Errors and Workarounds  
- Dependencies not found: https://www.bountysource.com/issues/31691001-sfm-dependencies-are-not-found-eigen  
- Reconstruct not declared in this scope: https://github.com/opencv/opencv_contrib/issues/476  
- SfM build error: https://github.com/opencv/opencv_contrib/issues/572  (this didn't help me actually. I still don't know how to solve this error.)  
- Doesn't find MatrixFunctions: http://stackoverflow.com/questions/30992759/building-opencv-fail-on-qiana (Note that when copying the eigen library it's required to copy the whole downloaded folder)   
- check comments: https://www.youtube.com/watch?v=Il31rop9uKo  
- https://github.com/opencv/opencv_contrib/issues/476  
- http://stackoverflow.com/questions/35690411/why-can-i-only-install-some-modules-from-opencv-after-make-install/35691005  

  
## OpenCV  
With every change I needed to rebuild OpenCV with this flags:  
cmake -D WITH_TBB=ON -D WITH_V4L=ON -D INSTALL_C_EXAMPLES=OFF -D INSTALL_PYTHON_EXAMPLES=ON -D BUILD_EXAMPLES=ON -D WITH_QT=OFF -D WITH_OPENGL=ON -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules -D WITH_VTK=ON -D BUILD_SHARED_LIBS=OFF -D EIGEN_INCLUDE_DIR=/usr/include/eigen3 ..  
  
  
Ceres-solver reconstruct not in scope error:  
http://qiita.com/ChaoticActivity/items/178d23508b92a09e59ea  
  
