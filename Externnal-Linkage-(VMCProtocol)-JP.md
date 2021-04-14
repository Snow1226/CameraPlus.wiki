## Externnal Linkage (VMCProtocol)
外部リンケージ機能を使用することにより、Camera Plusから[VirtualMotionCapture](https://vmc.info/)（以下VMCと表記）などのカメラ位置を制御できます。

![ExternalLinkage](https://github.com/Snow1226/CameraPlus/blob/master/img/4.10.0_Menu_ExternalLinkage_Sender.png)

### 1）Senderボタン
Senderボタンを有効にするには、layoutメニューからFit to Canvasを有効にする必要があります。
機能的には個別に合わせる必要はありませんが、VMCと画面合成を行う場合はトラブルが少ないので、制限を設けています。
他の用途のためにFit to Canvasを不要とするオプションを追加する予定です。

![VMC](https://github.com/Snow1226/CameraPlus/blob/master/img/vmcControlWPF.png)

VMCの詳細設定からOSCモーションで受信を有効にするチェックを入れ、ポート番号を確認してください。

**VMCを同じPCで動かしているものとしての説明です。**  
CameraPlusのExternnal LinkageメニューのSenderを押し、Addressが127.0.0.1、ポートがVMCと同じになっているのを確認してください。  
CameraPlusがSenderに設定すると、カメラ位置情報はCameraPlusから送信され、VMCの画面状態がCameraPlusの画面レイアウトと同じになります。  

### 2）Receiverボタン
この機能には[VMCAvatar Mod](https://github.com/nagatsuki/VMCAvatar-BS)が必要です。  
また、カメラ位置データを受信するには、外部から送信するアプリケーションが必要です。  
例えば、[pixiv FANBOX版**VMC**](https://akira.fanbox.cc/)など。