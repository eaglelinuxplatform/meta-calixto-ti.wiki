# Flashing Image to eMMC via USB:

**Prior to proceeding this step, Make sure you have installed `dfu-util` in the Ubuntu host machine and the following files in the directory:**

`tiboot3.bin`
`tispl.bin`
`u-boot.img`
`calixto-base.ext4`
`dfu-flasher.sh` 

- [AM62L_USB_DFU_Flasher](https://drive.google.com/file/d/1HhgCrAq6IeUhN6nxg5EGr8-h89eUVXO7/view?usp=drive_link)

Perform the flashing procedure from this directory.

**_**To create .ext4 from .tar.xz**_**
```python
cd <path-calixto-built-source>/filesystem

dd if=/dev/null of=calixto-base.ext4 bs=1M count=1536

mkfs.ext4 -F calixto-base.ext4

mkdir mnt_fs

sudo mount -t ext4 calixto-base.ext4 mnt_fs

sudo tar xvf calixto-base-image-am62l-stamp-1gb.rootfs.tar.xz -C mnt_fs

sudo umount mnt_fs
```

#### Target board debug uart terminal and Host terminal is in Black and Dark Magenta respectively. 

### 1. Power on the Evaluation Board in the USB DFU Mode 

Connect 12V supply to J5, Micro USB Cable to J13 and Host machine. Keep the evaluation board's **bootmode switch** in **0000** for USB DFU mode. 

Check if the dfu mode is detected in the host machine
```python
sudo dfu-util -l
```

<img width="905" height="217" alt="1" src="https://github.com/user-attachments/assets/ee935e40-12b0-43cc-8eb0-9ca8c76df5b2" />


### 2. Run the DFU flasher script

```python
sudo ./dfu-flasher.sh
```
<img width="905" height="707" alt="2" src="https://github.com/user-attachments/assets/4b3cc208-47b6-4f25-84da-fea7088f3f3f" />


once it loads the initial bootloaders , the flasher-script ask to interrupt the bootloader at autoboot stage.

### 3. Interrupt autoboot

Stop the U-Boot console during the autoboot countdown:

```python
Hit any key to stop autoboot:  0
```
<img width="895" height="622" alt="3" src="https://github.com/user-attachments/assets/9fff36d1-6459-4d9d-a741-27b72d1cb250" />


### 4. Initialize eMMC
At the U-Boot prompt, type:

```python
run dfu-init
```
<img width="895" height="37" alt="4" src="https://github.com/user-attachments/assets/47e7f8f6-38c4-4aea-80c2-44aa1c1ca73c" />


### 5. Confirm completion
Wait for the console to display:
```python
Writing GPT: success!
```
<img width="895" height="163" alt="5" src="https://github.com/user-attachments/assets/1cf67042-b03f-4404-b3c8-afcbac7c6a9d" />


Then press **Enter** in the **host terminal** to continue the script.

Wait for the Image transfer to complete

<img width="895" height="160" alt="6" src="https://github.com/user-attachments/assets/9d136942-463a-4e7c-97ec-2206c747bc0a" />



### 6. Apply boot configuration
Once image transfer completes, press Ctrl+C to exit the DFU wait state, then type:

```python
run dfu-flash 
```
<img width="895" height="127" alt="7" src="https://github.com/user-attachments/assets/933ad6e7-9fdc-4a73-a13c-38304a238a96" />

### 7. Confirm completion

Press **Enter** in the **host terminal** once dfu-flash completes.

<img width="905" height="269" alt="8" src="https://github.com/user-attachments/assets/5d47ed63-13b9-4ceb-b0a0-ff4fcf8bac04" />

### 8. Switch to eMMC Boot
Power off the board, Change the evaluation board's **bootmode switch** to **0100** to boot from eMMC and power on.

<img width="895" height="307" alt="9" src="https://github.com/user-attachments/assets/56da3f28-d202-4534-be04-e83503ee633d" />
<img width="895" height="308" alt="10" src="https://github.com/user-attachments/assets/46047b19-0107-47bc-bd0b-aaddd1f78352" />




