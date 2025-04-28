## 1. Host System Requirements

>Yocto releases tested on Host machine versions

   | Yocto | Host |
   | :--- | :--- |
   | Dunfell | `Ubuntu 18.04` |
   | Kirkstone | `Ubuntu 22.04` |

>Please ensure you have git installed in your host machine.

    sudo apt-get install git

>Create a work directory    
 
    mkdir calixto_workdir && cd calixto_workdir
    

>[!Note]
>
>Select the required `YOCTO-VERSION` variable from the table and use it in the repository clone commands. 

   | Yocto Release Name | Yocto Release Number | `YOCTO-VERSION` |
   | :--- | :--- | :--- |
   | Dunfell | 3.1 | `dunfell` |
   | Kirkstone | 4.0 | `kirkstone` |

>Clone poky repository.

    git clone -b {YOCTO-VERSION} git://git.yoctoproject.org/poky.git

>Clone Calixto's Meta Layer.

    git clone -b {YOCTO-VERSION}  https://github.com/eaglelinuxplatform/meta-calixto-ti.git

>Install the packages required for building the images

    cd meta-calixto-ti
>
    sudo ./install_prerequisites.sh 
>
    cd ../

>Setup the environment and Create yocto **build** directory.

    cd poky
>
    source oe-init-build-env ../build

>Add Calixto's Meta Layer to Yocto build system configuration 

     bitbake-layers add-layer ../meta-calixto-ti/                

>Select the machine form the table and update the configuration in the **conf/local.conf** file.

   | MACHINE | Details |
   | :--- | :--- |
   | `am335x-versa-nxt256` | 256MB DDR3 |
   | `am335x-versa-nxt512` | 512MB DDR3 |
   | `am335x-versa-nxt1024` | 1024MB DDR3 |

## 2.  Building the Reference Image

>Setup the environment: 

    cd  calixto_workdir/poky
>
    source oe-init-build-env ../build

>Run the bitbake command to initiate the build process

    bitbake calixto-image-minimal

## 3. Output Image Location

>Yocto Generated Images will be in the following directory: 

    ls calixto_workdir/build/tmp/deploy/images/<MACHINE>

## 4. Booting

### 4.1 SD Card
> 
> [!IMPORTANT]
> First check whether following files are in the calixto-images location
> 	
>   - [x]  **create-sdcard-boot.sh**
> 
>   - [x]  **MLO**
> 
>   - [x]  **MLO.byteswap**
>
>   - [x]  **u-boot.img**
> 


    ls calixto_workdir/calixto-images/<MACHINE>/sdcard/

>Copy the rootfs to calixto-images folder

    cd calixto_workdir/calixto-images/<MACHINE>/sdcard
>
    cp ../../../build/tmp/deploy/images/<MACHINE>/calixto-image-minimal-<MACHINE>-<TIMESTAMP>.rootfs.tar rootfs.tar 

>Insert SD Card in to the host system and prepare SD Card

     ./create-sdcard-boot.sh
 
>Now insert the same SD Card to the slot in the board, power ON.

### 4.2 eMMC
>
To utilize the built-in eMMC as the **rootfs** location, it must first be flashed. The image can either be flashed after booting from an SD Card. In situations where one doesn't have an SD card slot built into their custom board, the image can also be flashed through Ethernet.
> 
>- Flashing Image from SD Card.
>
>   - Boot from SD Card as described in the previous section. Then run following script in the target board.
>
          root@am335x-versa-nxt:~# cd /etc/
          root@am335x-versa-nxt:/etc# ./flash_emmc.sh
>
>   - After completion of flashing, Power OFF, Remove SD Card and Power ON. 

## 5. Generate SDK for Application Development

### 5.1 Create the SDK

>Navigate to the working directory, follow the **Setup the Environment** steps, and run the command to create SDK.

    bitbake -c populate_sdk calixto-image-minimal

### 5.2 Install the SDK

>Execute the SDK installation script and select the appropriate installation directory. (Default: /opt/poky/).

    cd calixto_workdir/build/tmp/deploy/sdk/
>
    ./poky-glibc-x86_64-calixto-image-minimal-cortexa8hf-neon-am335x-versa-nxt512-toolchain-4.0.26.sh


## 6. **Board power up and booting** ##

   > Connect 12V DC power supply to J1 connector, Connect USB cable on serial interface J3

```
Uart settings
--------------------
Baud rate : 115200
Data bits : 8
parity    : None
Stop bits : 1
```

```
Login details
---------------------
Root Username : root 

```
