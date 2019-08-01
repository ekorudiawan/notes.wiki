# Motion Planning pada Robot OpenMANIPULATOR-X Menggunakan ROS dan MoveIt

## Instalasi Package
Sebelum melakukan langkah-langkah di bawah ini, pastikan komputer telah terinstall dengan Sistem Operasi Ubuntu 18.04 dan ROS Melodic.
### Install ROS dependencies
```bash
sudo apt-get update
sudo apt-get install ros-melodic-ros-controllers 
sudo apt-get install ros-melodic-gazebo* 
sudo apt-get install ros-melodic-moveit* 
sudo apt-get install ros-melodic-industrial-core
```
### Install OpenMANIPULATOR Simulation Package
```bash
cd ~
mkdir OMX-MoveIt
cd OMX-MoveIt
mkdir src
cd src
git clone https://github.com/ROBOTIS-GIT/open_manipulator_simulations.git
git clone https://github.com/ROBOTIS-GIT/open_manipulator.git
cp -r open_manipulator/open_manipulator_description ./
rm -rf open_manipulator
cd ..
catkin_make -j8
```
Untuk melakukan ujicoba apakah simulator sudah berhasil di-install, jalankan gazobo dengan perintah berikut ini. 
```bash
source devel/setup.bash
roslaunch open_manipulator_gazebo open_manipulator_gazebo.launch
```
Pastikan robot muncul pada window gazebo
![](https://i.imgur.com/DJnG3I5.png)

## Membuat MoveIt Package Konfigurasi MoveIt
```bash
roslaunch moveit_setup_assistant setup_assistant.launch
```
## Pengujian Menggunakan Gazebo Simulator dan RVIZ
Problem jika model robot tidak muncul di RVIZ.
Masalah pada parsing tanda desimal separator
```bash
export LC_NUMERIC=en_US.UTF-8
```

## Membuat Program Motion Planning dengan Python