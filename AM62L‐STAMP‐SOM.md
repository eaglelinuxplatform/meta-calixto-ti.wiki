## 1. Host System Requirements

>Yocto releases tested on Host machine versions

   | Yocto | Host |
   | :--- | :--- |
   | Scarthgap | `Ubuntu 22.04` |

>Please ensure you have git installed in your host machine.

    sudo apt-get install git

>Clone work directory repository    
 
    git clone https://git.ti.com/git/arago-project/oe-layersetup.git calixto_workdir
>
    cd calixto_workdir
   
>[!Note]
>
>Select the required `OECONFIG-FILE` variable from the table and use it in the Yocto layer configuration command. 

   | Yocto Release | oeconfig-file Version | `OECONFIG-FILE` |
   | :--- | :--- | :--- |
   | Scarthgap | 11.01.16.13 | `processor-sdk-scarthgap-11.01.16.13-config.txt` |
 
>Configure Yocto layers.

    ./oe-layertool-setup.sh -f configs/processor-sdk/<OECONFIG-FILE>

>[!Note]
>
>Select the required `YOCTO-VERSION` variable from the table and use it in the repository clone commands. 

   | Yocto Release Name | Yocto Release Number | `YOCTO-VERSION` |
   | :--- | :--- | :--- |
   | Scarthgap | 5.0 | `scarthgap` |

>Clone Calixto's Meta Layer.

    cd sources
>
    git clone -b {YOCTO-VERSION}  https://github.com/eaglelinuxplatform/meta-calixto-ti.git

>Install the packages required for building the images

    cd meta-calixto-ti
>
    sudo ./install_prerequisites.sh 
>
    cd ../../build
>
    . conf/setenv

>Add Calixto's Meta Layer to Yocto build system configuration

    bitbake-layers add-layer ../sources/meta-calixto-ti                

>Select the machine form the table and update the configuration in the **conf/local.conf** file.

   | MACHINE | Details |
   | :--- | :--- |
   | `am62l-stamp-1gb` | 1GB LPDDR4 |
   | `am62l-stamp-2gb` | 2GB LPDDR4 |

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
