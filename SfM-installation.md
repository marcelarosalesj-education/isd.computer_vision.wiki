## INSTRUCTIONS  
http://docs.opencv.org/3.1.0/db/db8/tutorial_sfm_installation.html  
Notice versions required! Since I downloaded eigen 3.2.7 because apt-get always installed 3.2.0 (and sfm needs at least 3.2.2) I needed to add this when building ceres-solver: cmake -D EIGEN_INCLUDE_DIR=/usr/include/ ..    

Commands to install ceres:   
> git clone https://ceres-solver.googlesource.com/ceres-solver  
> cd ceres-solver  
> mkdir build && cd build  
> cmake -D EIGEN_INCLUDE_DIR=/usr/include/eigen3 ..  
> make -j4   
> make test  
> sudo make install    


# Eigen Library  
http://eigen.tuxfamily.org/index.php?title=Main_Page  
Other versions: https://bitbucket.org/eigen/eigen/downloads?tab=tags    

Eigen Installation Commands & Build the library:  
> cd ~/Downloads  
> tar xzf eigen-eigen-5097c01bcdc4.tar.bz2  
> mv eigen-eigen-5097c01bcdc4 eigen3  
> cd eigen3  
> mkdir build  
> cd build  
> cmake -D CMAKE_INSTALL_PREFIX=/usr ..  
> sudo make install  
Based (just a little) on this link and own experience: http://askubuntu.com/questions/250001/how-do-i-install-eigen2  
At the end I installed Eigen as the INSTALL document in the folder.

Compile: g++ -std=c++11 -I/usr/include/eigen3 first_eigen.cpp -o my_exec  
http://askubuntu.com/questions/491067/eigen-installation-seemed-to-work-but-i-still-cant-make-eigen-work    

# Ceres-solver Library  
https://github.com/ceres-solver/ceres-solver  

# Errors and Workarounds  
dependencies not found: https://www.bountysource.com/issues/31691001-sfm-dependencies-are-not-found-eigen  
reconstruct not declared in this scope: https://github.com/opencv/opencv_contrib/issues/476  
sfm build error: https://github.com/opencv/opencv_contrib/issues/572  (this didn't help me actually. I think I solved this error reinstalling ceres with the right eigen version.)  
Doesn't find MatrixFunctions: http://stackoverflow.com/questions/30992759/building-opencv-fail-on-qiana (Note that when copying the eigen library it's required to copy the whole downloaded folder)   
  
  
# OpenCV  
With every change I needed to rebuild OpenCV with this flags:  
cmake -D WITH_TBB=ON -D WITH_V4L=ON -D INSTALL_C_EXAMPLES=OFF -D INSTALL_PYTHON_EXAMPLES=ON -D BUILD_EXAMPLES=ON -D WITH_QT=OFF -D WITH_OPENGL=ON -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules -D WITH_VTK=ON -D BUILD_SHARED_LIBS=OFF -D EIGEN_INCLUDE_DIR=/usr/include/eigen3 ..
