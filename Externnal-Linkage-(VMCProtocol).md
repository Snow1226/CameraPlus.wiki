## Externnal Linkage (VMCProtocol)
By using the external linkage function  
You can control the camera position such as [VirtualMotionCapture](https://vmc.info/)(referred to as **VMC**) from Camera Plus.  

![ExternalLinkage](https://github.com/Snow1226/CameraPlus/blob/master/img/4.10.0_Menu_ExternalLinkage_Sender.png)

### 1) Sender Button
You need to enable Fit to Screen from the Layout menu to enable the Sender button.  
As a function, it is not necessary to fit separately, but when performing screen composition with **VMC**,   
there are less troubles, so I can write restrictions now.  
We will add release options for other uses.  

![VMC](https://github.com/Snow1226/CameraPlus/blob/master/img/vmcControlWPF_eng.png)

Check Enable OSC motion receiver of VMC Protocol Motion receiver from Setting of **VMC**, Check the Port number.

Press Sender in the External Linkage menu of CameraPlus, and enter the number displayed by the Check IP button of VMC in the Address below, 127.0.0.1 if you are running VMC on the same PC, or if you are running on another PC. Please give me.
Also, enter the Port described in **VMC** in Port.  
When **VMC** is set to free camera mode, location information is sent from Camera Plus and it becomes the same as the screen layout of Camera Plus.  

### 2) Receiver Button
This feature requires [VMCAvatar Mod](https://github.com/nagatsuki/VMCAvatar-BS).  
Also, in order to receive camera position data, an application that sends from the outside is required.  
For example, [pixiv FANBOX version **VMC**](https://akira.fanbox.cc/) etc.