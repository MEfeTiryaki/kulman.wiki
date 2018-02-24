# Yükleme

## Ubuntu

## Eclipse
[Buradan indir](https://www.eclipse.org/downloads/packages/release/Neon/3)
```
A Java Runtime Environment (JRE) or Java Development Kit (JDK)
must be available in order to run Eclipse. No Java virtual machine
was found after searching the following locations:
/home/efe/Downloads/eclipse/jre/bin/java
java in your current PATH
```

```
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
sudo apt-get install oracle-java8-installer

```
Eclipse'i terminalde açabilmek için gerekli adımlar.
https://stackoverflow.com/questions/13603173/eclipse-installation-and-how-to-run-it-on-ubuntu

## ROS Kinetics

Kaynakları ekle
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list' 
```
Anahtarı ayarla
```
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```
Güncelle
```
sudo apt-get update
```
yüklemeyi başlatmak için 
```
sudo apt-get install ros-kinetic-desktop-full
```
Bu biraz uzun sürebilir.
## Gazebo 

## Catkin tools
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
```
```
sudo apt-get update
sudo apt-get install python-catkin-tools
```
### Neden catkin_tools
 _catkin_tools_ ROS boyununca geliştirilmiş bir derleyicidir. Temel olarak küçük birimlere bölünmüş büyük çaplı yazılımları geliştirilmesinde kolaylık sağladığını söyleyebiliriz.

### Yükleme 
Aşağıda gerekli adımlar özetlenmiştir. Yükleme yöntemini daha ayrıntılı olarak görmek isterseniz, Catkin_tools'un kendi eğitselleri ve yükleme [kılavuzunu](https://catkin-tools.readthedocs.io/en/latest/installing.html) izleyebilirsiniz. 

Terminalinize aşağıdakileri yapıştırın.
```sh
 sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
 wget http://packages.ros.org/ros.key -O - | sudo apt-key add 
```
Yukarıdakileri çalıştıktan sonra apt_get install ile catkin_tools'u yükleyebilirsiniz.
```sh
* sudo apt-get update
* sudo apt-get install python-catkin-tools
```
### Catkin tools nasıl kullanılır
Catkin çalışma ortamınızı oluşturunuz. Biz burada catkin_ws adını verdik ama siz başka ad koyabilirsiniz. Çoğunlukla birden fazla proje üzerinde çalışırken her biri için ayrı çalışma ortamınızın olmasının yararı var.
```sh
 cd ~
 mkdir catkin_ws
 mkdir catkin_ws/src
```
Kolay bir başlangıç olması için öncelikle doğrudan catkin'i başlatacağız. Aşağıda daha ileri düzeyler için açıklama var.
```sh
catkin init 
```
Bu kod ile build,devel ve log diye 3 tane yeni klasör catkin_ws içinde belirmiş olmalı. Şimdi catkin düzenini ayarlamamaız gerekli.
```sh
catkin config 
```
yazarak Catkin şuanki düzenini göre bilirsiniz. Burada önemli başlıklar, Profile : default , Extending: /opt/ros/kinetic, Source Space: /home/"user"/catkin_ws/src , Log/Build/Devel/Install Space, Additional CMake Args. Bir öncelikle sonuncuyu değiştireceğiz. 
```sh
catkin config -DCMAKE_BUILD_TYPE=Release -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_CXX_COMPILER_ARG1=-std=c++11
```
Release moduna ayarladığımız için dergelerimiz derlendiğinde daha az yer tutacak ve derleme süreci biraz daha kısa sürecek. Ancak, dergemizde yanlışlık varsa, bunu bulmamız biraz daha zor olacaktır. ikinci bir seçenek olarak şunu da kullanabilirsiniz. 
```sh
catkin config -DCMAKE_BUILD_TYPE=Debug -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_CXX_COMPILER_ARG1=-std=c++11
catkin config --init -x _debug
```
Bu düzen daha çok bellek kullanıcak ve dergenin derlenmesi daha uzun sürecektir. Ancak, derge dönerken oluşan hataları göre bileceksiniz .

 
Profile kullanımı.
....

## Github 
[Yüklemek için](https://www.liquidweb.com/kb/install-git-ubuntu-16-04-lts/)
### Git nasıl kullanılır
```sh
 mkdir ~/git
 cd ~/git
```
Yüklenecek tüm repolar
```sh
- git clone "repo_link_here"
- git clone https://bitbucket.org/leggedrobotics/any_common.git
```
ilgili boğçaları çalışma ortamınızın kaynaklarına(src) ekleyin 
```sh
 ln -sn ~/git/"ilgili_bohça" catkin_ws/src/
```
Sonrasında çalışma ortamınızı başlatmak için aşağıdaki kodları çalıştırın
```sh
 cd ~/catkin_ws
 catkin init
 catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
 catkin build arac"
```
### Birtakım kullanışlı kodlar
Bazı kullanışlı git komutlarını aşağıda verilmiştir.

```sh
catkin clean "package"
```

```sh
catkin build "package" --no-dep
```


## Benzetimi döndürme
```sh
cd ~/catkin_ws 
source devel/setup.bash
roslaunch arac_sim sim.launch
```
Biraz bekleyince Rviz açılmış olmalı. Şimdi ikinci bir terminal açarak 
```sh
rosrun turtlesim turtle_teleop_key 
```
kodunu çalıştırın ve bu terminal seçili olduğu sürece ok tuşlarıyla robotu oynatabilirsiniz



### SSH ile belge çekme

