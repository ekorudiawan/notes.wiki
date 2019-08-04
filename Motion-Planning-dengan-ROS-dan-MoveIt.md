# Motion Planning Menggunakan ROS dan MoveIt

Tulisan ini merupakan tutorial setup dan konfigurasi MoveIt pada robot manipulator. Untuk study case digunakan robot OpenMANIPULATOR-X dari Robotis. Tahapan konfigurasi pada tutorial ini dapat digunakan untuk konfigurasi robot manipulator jenis apapun, dengan sedikit penyesuaian.

Secara umum tahapan setup dan konfigurasi pada MoveIt dibagi menjadi berikut ini:

1. Membuat robot model menggunakan URDF.
2. Melakukan setup dan konfigurasi menggunakan **MoveIt Setup Assistant**.
3. Uji coba motion planning menggunakan RVIZ.
4. Uji coba motion planning menggunakan RVIZ dan Gazebo.
5. Uji coba motion planning menggunakan Python dan Gazebo.

Pada tutorial ini tidak membahas cara membuat robot model menggunakan URDF. File URDF dari model robot didapatkan dari source code Robotis kemudian dimodifikasi dan digunakan untuk melakukan simulasi pada software Gazebo. Modifikasi dilakukan untuk merubah tipe joint controller agar simulator robot bisa dikontrol secara langsung dari MoveIt.

## 1. Instalasi Package

Sebelum melakukan langkah-langkah di bawah ini, pastikan komputer telah ter-*install* dengan Sistem Operasi Ubuntu 18.04 dan ROS Melodic.

**Install ROS dependencies**

```bash
sudo apt-get update
sudo apt-get install ros-melodic-ros-controllers 
sudo apt-get install ros-melodic-gazebo* 
sudo apt-get install ros-melodic-moveit* 
sudo apt-get install ros-melodic-industrial-core
```

**Install OpenMANIPULATOR-X Simulation Package**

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

**Testing Robot Simulator**

Untuk melakukan uji coba apakah simulator sudah berhasil di-*install* dan dapat dijalankan ketikkan perintah berikut ini pada terminal.

```bash
source devel/setup.bash
roslaunch open_manipulator_gazebo open_manipulator_gazebo.launch
```

Jika proses instalasi berjalan dengan benar maka model robot manipulator akan muncul pada Gazebo.

![](https://i.imgur.com/DJnG3I5.png)

**Merubah Konfigurasi Controller Simulator OpenMANIPULATOR-X**

Secara default tipe joint controller pada simulator OpenMANIPULATO-X adalah **JointPositionController**. Agar simulator dapat dikontrol melalui MoveIt, maka konfigurasi ini harus dirubah menjadi **JointTrajectoryController**. Untuk merubah konfigurasi controller ikuti langkah-langkah berikut ini.

1. Mengganti file konfigurasi joint controller pada file **open_manipulator_controller.launch**

    ```bash
    ../launch/open_manipulator_controller.launch
    ```
    
    Ganti file konfigurasi controller menjadi gazebo_controller.yaml
    
    ```xml
    <launch>
      <arg name="use_robot_name" default="open_manipulator"/>

      <!-- Load joint controller configurations from YAML file to parameter server -->
      <!-- Bagian ini harus mendefinisikan file konfigurasi controller yang digunakan -->
      <rosparam file="$(find open_manipulator_gazebo)/config/gazebo_controller.yaml" command="load" 
      ns="$(arg use_robot_name)"/>

      <!-- load the controllers -->
      <node name="controller_spawner" pkg="controller_manager" type="spawner" respawn="false"
      output="screen" ns="$(arg use_robot_name)" args="joint_state_controller arm_controller hand_controller"/>

      <!-- Run gripper sub position publisher -->
      <node name="gripper_sub_publisher" pkg="open_manipulator_gazebo" type="gripper_sub_publisher" 
      output="screen" ns="$(arg use_robot_name)"/>

    </launch>
    ```

2. Pada file gazebo_controller.yaml tambahkan konfigurasi untuk **JoinTrajectoryController** seperti di bawah ini.

    ```yaml
    gazebo_ros_control:
      pid_gains:
        joint1:
          p: 100000.0
          i: 1000.0
          d: 100.0
          i_clamp: 0.2
          antiwindup: false
          publish_state: true
        joint2:
          p: 100000.0
          i: 1000.0
          d: 500.0
          i_clamp: 0.2
          antiwindup: false
          publish_state: true
        joint3:
          p: 100000.0
          i: 1000.0
          d: 500.0
          i_clamp: 0.2
          antiwindup: false
          publish_state: true
        joint4:
          p: 100000.0
          i: 1000.0
          d: 500.0
          i_clamp: 0.2
          antiwindup: false
          publish_state: true
        gripper:
          p: 100000.0
          i: 1000.0
          d: 500.0
          i_clamp: 0.2
          antiwindup: false
          publish_state: true
        gripper_sub:
          p: 100000.0
          i: 250.0
          d: 1000.0
          i_clamp: 0.2
          antiwindup: false
          publish_state: true

    # Bagian di bawah ini adalah penambahan untuk mengaktifkan konfigurasi JointTrajectoryController
    joint_state_controller:
      type: joint_state_controller/JointStateController
      publish_rate: 1000

    arm_controller:
      type: position_controllers/JointTrajectoryController
      joints:
        - joint1
        - joint2
        - joint3
        - joint4
      constraints:
        goal_time: 0.6
        stopped_velocity_tolerance: 0.05
        joint1: {trajectory: 0.1, goal: 0.1}
        joint2: {trajectory: 0.1, goal: 0.1}
        joint3: {trajectory: 0.1, goal: 0.1}
        joint4: {trajectory: 0.1, goal: 0.1}
      stop_trajectory_duration: 0.5
      state_publish_rate:  25
      action_monitor_rate: 10

    hand_controller:
      type: position_controllers/JointTrajectoryController
      joints:
        - gripper
        - gripper_sub
      constraints:
        goal_time: 0.6
        stopped_velocity_tolerance: 0.05
        gripper: {trajectory: 0.1, goal: 0.1}
        gripper_sub: {trajectory: 0.1, goal: 0.1}
      stop_trajectory_duration: 0.5
      state_publish_rate:  25
      action_monitor_rate: 10
    ```
    
**Testing Robot Simulator Setelah Konfigurasi Joint Controller**

Setelah melakukan perubahan pada kedua file tersebut lakukan uji coba kembali untuk menjalankan simulator pada Gazebo seperti langkah sebelumnya. Pastikan robot muncul pada Gazebo dan jika simulator dijalankan, konfigurasi lengan robot berada pada posisi default.

## 2. Melakukan Konfigurasi MoveIt

Pada tahapan ini akan dijelaskan tahapan untuk melakukan konfigurasi robot pada **MoveIt Setup Assistant**. Pada proses konfigurasi ini, secara umum proses yang dilakukan adalah sebagai berikut:

1. Membuat collusion matrix
2. Konfigurasi virtual joint
3. Membuat planning group (mendefinisikan IK solver dan algoritma motion planning yang akan digunakan)
4. Membuat robot pose

**Sedikit Penjelasan tentang Planning Groups**

Secara garis besar lengan robot dapat dikelompokkan menjadi beberapa group. Sebagai contoh pada robot OpenMANIPULATOR-X dapat dikelompokkan menjadi dua bagian yaitu arm dan hand (gripper). Bagian arm digunakan untuk mencapai goal pose yang diinginkan dan bagian hand untuk memegang benda (object). Pada tutorial ini robot arm akan di kelompokkan menjadi dua group tersebut yaitu arm dan hand.

Untuk dapat melakukan motion planning tentunya membutuhkan inverse kinematics solver dan algorithma motion planning. **MoveIt** telah menyediakan beberapa algorithma inverse kinematics solver dan algoritma motion planning yang dapat digunakan untuk melakukan manipulation pada robot manipulator tipe apapun. Pada bagian **Planning Groups** ini kita dapat memilih inverse kinematics solver dan algoritma motion planning yang akan digunakan pada robot. Algorithma IK solver dan motion planning ini juga bisa menggunakan algoritma custom yang tidak tersedia di library, namun hal ini tidak dibahas pada tutorial ini.

**Langkah Konfigurasi**

Langkah-langkah melakukan konfigurasi robot arm menggunakan **MoveIt** adalah sebagai berikut ini. 

1. Jalankan **MoveIt Setup Assistant** dengan perintah berikut ini.

    ```bash
    roslaunch moveit_setup_assistant setup_assistant.launch
    ```
    
    ![](https://i.imgur.com/vltsZIH.png)

2. Pilih **Create New MoveIt Configuration Package**, kemudian masukkan file URDF dari model robot yang akan dikonfigurasi.

    ![](https://i.imgur.com/rH3a7eu.png)
    
3. Setelah itu klik tombol **Load Files**, jika file URDF tidak bermasalah maka 3D model dari robot akan muncul pada sebelah kanan.

    ![](https://i.imgur.com/vqtcbqB.png)
    
4. Langkah selanjutnya adalah membuat collisions matrix. Klik menu **Self-Collisions** pada bagian kiri atas. Kemudian klik tombol **Generate Collisions Matrix**.

    ![](https://i.imgur.com/AfWIG1Q.png)
    
5. Lanjutkan konfigurasi pada menu **Virtual Joints**. 
    
    Buat virtual joint baru dengan nama fixed_base dengan konfigurasi sebagai berikut:
    **Child Link:** world
    **Parent Frame Name:** world
    **Joint Type:** fixed.
    
    ![](https://i.imgur.com/oNpLSaR.png)
    
6. Tahapan selanjutnya adalah mendefinisikan **Planning Groups** untuk bagian arm. 

    Konfigurasi untuk group arm adalah sebagai berikut:
    **Group Name:** arm
    **Kinematic Solver:** kdl
    **Group Default Planner:** RRT
    
    ![](https://i.imgur.com/X9qh5En.png)
    
    Selanjutnya klik tombol **Add Joints** untuk mendefinisikan joint mana saja yang ada pada group ini.
    
    Masukkan joint berikut ini pada group arm:
    * joint1
    * joint2
    * joint3
    * joint4
    
    Lanjutkan dengan menekan tombol **Save**.
    
    ![](https://i.imgur.com/fYVXniZ.png)
    
7. Lakukan proses yang sama untuk menambahkan **Planning Groups** untuk bagian hand.

    Konfigurasi untuk group hand adalah sebagai berikut:
    **Group Name:** hand
    **Kinematic Solver:** kdl
    **Group Default Planner:** RRT
    
    Masukkan joint berikut ini pada group hand:
    * gripper
    * gripper_sub

    ![](https://i.imgur.com/Bljj9cZ.png)
    
8. Setelah proses konfigurasi selesai maka tampilan pada menu **Planning Groups** seperti berikut ini

    ![](https://i.imgur.com/mtHy0BQ.png)
    
9. Menu **Robot Pose** digunakan untuk membuat dan menyimpan konfigurasi dari robot pose. Konfigurasi ini nantinya dapat dipanggil ketika membuat program. Sebagai contoh akan dibuat pose untuk posisi default robot dengan nama **init_pose** dan posisi lengan robot berada diatas dengan nama **up_pose**.

    Untuk membuat pose baru tekan tombol **Add Pose**. Kemudian beri nama pada **Pose Name** dan pilih **Planning Group** yang akan digunakan. 
    
    Contoh untuk **init_pose** konfigurasinya sebagai berikut:
    * **Pose Name:** init_pose
    * **Planning Groups:** arm
    * **joint1:** 0.0
    * **joint2:** 0.0
    * **joint3:** 0.0
    * **joint4:** 0.0
        
    ![](https://i.imgur.com/gFQS28T.png)

    Untuk **up_pose** konfigurasinya adalah sebagai berikut:
    * **Pose Name:** up_pose
    * **Planning Groups:** arm
    * **joint1:** 0.0
    * **joint2:** 0.0
    * **joint3:** -0.7854
    * **joint4:** 0.7854

    ![](https://i.imgur.com/J3NBUYE.png)

10. Tahapan selanjutnya mendefinisikan end effector. Tekan tombol **Add End Effector** untuk membuat konfigurasi end effector.

    Konfigurasinya adalah sebagai berikut:
    * **End Effector Name:** hand
    * **End Effector Groups:** hand
    * **Parent Link:** link4
    * **Parent Groups:** arm

    ![](https://i.imgur.com/4Lb6vTf.png)
    
11. Pada menu **Author Information** masukkan informasi nama dan email Anda.

    ![](https://i.imgur.com/obJyj03.png)
    
12. Tahapan terakhir adalah melakukan *generate* package dari setup dan konfigurasi yang telah dilakukan. Buat folder baru dengan nama **open_manipulator_moveit_config**. Kemudian pilih folder tesebut sebagai lokasi *package* yang akan di-*generate*. Klik **Generate Package** untuk meng-*generate* package.

    ![](https://i.imgur.com/CRAJ7TN.png)
    

## 3. Menjalankan MoveIt Motion Planner dengan RVIZ

Pada tahapan ini akan dilakukan uji coba melakukan motion planning pada robot manipulator dengan menggunakan RVIZ untuk mendapatkan solusi motion planning dari MoveIt. Perlu diketahui bahwa visualisasi yang muncul di RVIZ merupakan ilustrasi solusi motion planning yang diperoleh. Pada dasarnya robot belum digerakkan oleh data planning tersebut. Karena untuk menggerakkan robot dengan hasil planning tersebut perlu dilakukan konfigurasi controller pada MoveIt agar data planning bisa dihubungkan ke hardware robot ataupun Gazebo simulator. Hal ini akan dijelaskan pada bagian selanjutnya.

Tahapan untuk menjalankan motion planner dengan RVIZ:

1. Jalankan demo launch file 

    ```bash
    roslaunch open_manipulator_moveit_config demo.launch
    ```
    
    ![](https://i.imgur.com/x9od3kd.png)
    
2. Untuk menjalankan motion planning klik menu **Planning**. Pada menu **Planning Group** pilih arm. Pada **Goal State** pilih target pose yang diinginkan. Konfigurasi robot pose yang telah dibuat pada tahap konfigurasi akan muncul dibagian ini dan dapat digunakan sebagai goal pose. Klik tombol **Plan** untuk memulai melakukan planning. Solusi motion planning yang diperoleh dari MoveIt akan ditampilkan pada RVIZ dalam bentuk illustrasi pergerakan robot.

    ![](https://i.imgur.com/QJ6PX3g.png)

## 4. Menghubungkan MoveIt, Gazebo dan RVIZ untuk Melakukan Simulasi

Pada tahap ini data motion planning dari MoveIt akan digunakan untuk menggerakkan joint robot pada Gazebo simulator. Pada tahapan ini perlu dilakukan konfigurasi controller pada MoveIt agar joint trajectory yang di generate oleh MoveIt dapat terhubung ke **JointTrajectoryController** pada Gazebo simulator.

Langkah-langkah menghubungkan MoveIt ke Gazebo.

1. Membuat file controller.yaml pada folder config di package MoveIt

    ```yaml
    controller_list:
      - name: open_manipulator/arm_controller
        action_ns: follow_joint_trajectory
        type: FollowJointTrajectory
        default: true
        joints:
          - joint1
          - joint2
          - joint3
          - joint4
      - name: open_manipulator/hand_controller
        action_ns: follow_joint_trajectory
        type: FollowJointTrajectory
        default: true
        joints:
          - gripper
          - gripper_sub
    ```
    
2. Membuat launch file baru dengan nama test.launch

    ```xml
    <launch>
      <!-- Pada bagian ini masukkan file parameter untuk controller yang digunakan -->
      <rosparam command="load" file="$(find open_manipulator_moveit_config)/config/controllers.yaml"/>

      <include file="$(find open_manipulator_moveit_config)/launch/planning_context.launch" >
        <arg name="load_robot_description" value="true" />
      </include>

      <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
        <param name="/use_gui" value="false"/>
        <!-- Pada bagian ini tambahkan source joint state dari manipulator yang akan dikontrol -->
        <rosparam param="/source_list">[open_manipulator/joint_states]</rosparam>
      </node>

      <include file="$(find open_manipulator_moveit_config)/launch/move_group.launch">
        <arg name="publish_monitored_planning_scene" value="true" />
      </include>

      <!-- Bagian ini berfungsi untuk menjalankan RVIZ pada saat file di launch -->
      <include file="$(find open_manipulator_moveit_config)/launch/moveit_rviz.launch">
        <arg name="config" value="true"/>
      </include>

    </launch>
    ```
    
3. Jalankan launch file tersebut

    ```bash
    roslaunch open_manipulator_moveit_config test.launch
    ```

4. Kemudian lakukan hal yang sama untuk melakukan planning pada RVIZ dan execute planning tersebut. Jika konfigurasi telah benar maka robot arm pada Gazebo akan bergerak sesuai dengan planning trajectory yang digenerate oleh MoveIt.
    
## 5. Membuat Program Motion Planning Menggunakan Python

**Program Motion Planning untuk Memanggil Nama Pose**

```python
import sys 
import rospy 
import moveit_commander

def main():
    print("MoveIt Commander Running")
    moveit_commander.roscpp_initialize(sys.argv)
    rospy.init_node("named_target_publisher")
    arm = moveit_commander.MoveGroupCommander("arm")
    gripper = moveit_commander.MoveGroupCommander("hand")
    
    while not rospy.is_shutdown():
        arm.set_named_target("init_pose")
        plan = arm.go(wait=True)
        print("Planning to init_pose")
        rospy.sleep(5)
        arm.set_named_target("up_pose")
        plan = arm.go(wait=True)
        print("Planning to up_pose")
        rospy.sleep(5)
        arm.set_named_target("left_up_pose")
        plan = arm.go(wait=True)
        print("Planning to left_up_pose")
        rospy.sleep(5)
        arm.set_named_target("right_up_pose")
        plan = arm.go(wait=True)
        print("Planning to right_up_pose")
        rospy.sleep(5)
        
if __name__ == "__main__":
    main()
```

## 6. Integrasi MoveIt dengan Sensor
Next update.

## Masalah dan Solusi

1. RVIZ tidak menampilkan visualisasi robot ketika dijalankan.
    Masalah ini disebabkan karena format penomoran di komputer menggunakan tanda koma sebagai pemisah bilangan, sehingga file URDF tidak dapat diparsing oleh ROS.
    
    Solusi :  
    ```bash
    export LC_NUMERIC=en_US.UTF-8
    ```
## Catatan Penting

1. Output dari MoveIt berupa joint trajectory dimana motor yang akan digunakan untuk robot arm harus support dengan joint trajectory control.

## Update Selanjutnya

1. Membuat URDF robot model agar bisa digunakan pada MoveIt
2. Membuat custom inverse kinematics solver untuk MoveIt
3. Mencoba menggunakan IKfast sebagai invers kinematics solver pada MoveIt
4. Menambahkan world model 
5. Menambahkan konfigurasi sensor untuk MoveIt
6. Mencoba mengontrol servo dynamixel dengan MoveIt
7. Membuat controller yang bisa diinputkan joint trajectory. atau mungkin ada motor driver yang support joint trajectory control.