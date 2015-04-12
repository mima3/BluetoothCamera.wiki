# Bluetoothカメラモニター
このアプリケーションはAndroid端末のカメラの映像をBluetoothを経由してモニタリングします。  

##入手先
https://github.com/mima3/BluetoothCamera/wiki/ReleaseNote

##動作環境
* Android SDK: 7以上
* Windows: Windows7

###確認済みの環境
Android  
* XPERIA SO-01B
* XPERIA SO-02G

PC  
* Windows7 64bit Memory:8G

## 使い方
### PCでカメラを監視する方法
1.PCと使用するAndroidをペアリングします。  
ペアリングについては下記のページを参考にしてください。  
http://faq.ymobile.jp/faq/view/102934

2.PC側のアプリケーションを起動し、「接続」ボタンを押します。   
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0001.png)

3.接続に成功した場合、下記のようなログが出力されます。  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0002.png)

4.Android側で、送信先を選択します。  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0003.png)

5.カメラのプレビューが表示されて、カメラの画像が転送開始されます。  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0004.png)

6.データが受信されると、PC側で新しいウィンドウが起動します。  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0005.png)

PCでは複数のAndroidからカメラの画像を受信することができます。  

PCではカメラに対して以下の操作が行えます。  
  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0007.png)
照明の点灯・消灯を行うことができます。  
照明機能は、Android側が対応していない場合、使用できません。

![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0006.png)
カメラ画像をAVIで録画を開始します。  

![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0008.png)
録画を停止します。  



### Androidでカメラを監視する方法
1.使用するAndroid同士をペアリングします。  

2.モニターをするAndroid端末でアプリケーションを起動して、「モニター開始」ボタンを押します。  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0009.png)

3.接続が可能になると下記の画面が表示されます。  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0010.png)

4.監視対象のAndroidでアプリケーションを起動して、モニターを行うAndroid端末を選択します。  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0011.png)

5.カメラのプレビューが表示されて、カメラの画像が転送開始されます。  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0012.png)

6.データが受信されると、モニター中のAndroidに受信した画像を表示します。  
![タイトル](https://raw.githubusercontent.com/mima3/BluetoothCamera/master/images/help0013.png)

現在のAndroidのモニターは一度に一台のAndroidしか監視することができません。

## ドキュメント
* [インターフェイス](Interface)
* [リリースノート](ReleaseNote)