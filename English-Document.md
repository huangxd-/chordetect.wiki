## Install

### Nginx

1. Download the code to the specified directory, such as /root/xxx (there are too many audio source files, which causes the whole project to be relatively large)

```shell
git clone https://github.com/huangxd-/chordetect.git
``` 

2. Modify the nginx configuration file (nginx.conf) and add server

```shell
    server {
        listen 7777;

        location / {
            index index.html;
            root /root/xxx/chordetect/;
        }
    }
``` 

3. Reload nginx

```shell
service nginx reload
``` 

4. Visit link http://{ip}:7777

### CloudFlare Pages

1. First fork the chordetect project to your own github account

2. Open cloudflare pages, click "Create Project"
![](https://gitee.com/huangxd/imges/raw/master/pycharm/e0ocOe.png)

3. Choose to connect to Git
![](https://gitee.com/huangxd/imges/raw/master/pycharm/7OP7Wd.png)

4. Select your chordetect repository

5. Traditional static pages, just click save and deploy
![](https://gitee.com/huangxd/imges/raw/master/pycharm/CpPKTC.png)

## Bluetooth MIDI device connection tutorial

`Wired connection method: Connect the MIDI device to the browser device to directly identify the MIDI device. If it is a Bluetooth device, please refer to the methods at each device below`

### Windows10

`Download the two software in advance`
- [midiberry](https://apps.microsoft.com/store/detail/midiberry/9N39720H2M05)
- [LoopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)

1. Let your Windows10 system connect to bluetooth midi devices. Open "Devices" in "Computer Settings" of Windows 10, click "+Add Bluetooth or other devices", as shown below<br>
![](https://gitee.com/huangxd/imges/raw/master/pycharm/ZMcRGx.png)

2. Click "Bluetooth", after entering, click "DOREMiDi" to connect to the Bluetooth MIDI device<br>
![](https://gitee.com/huangxd/imges/raw/master/pycharm/z0yPzZ.png) <br>
![](https://gitee.com/huangxd/imges/raw/master/pycharm/THKDYV.png) <br>
![](https://gitee.com/huangxd/imges/raw/master/pycharm/MUIahc.png) <br>
`Now the computer system is successfully connected to the Bluetooth MIDI, but the connection is still not working, because although the system is connected to this device, it does not know that it is a MIDI device`
3. Double-click to open the newly downloaded "midiberry", and the following interface will appear after opening and running<br>
![](https://gitee.com/huangxd/imges/raw/master/pycharm/FqU29x.png) <br>
![](https://gitee.com/huangxd/imges/raw/master/pycharm/BP8ftL.png)

4. Open the virtual MIDI device software "loopMIDI" to generate a virtual MIDI entry "loopMIDI Port"; then select "DOREMiDi" (Bluetooth MIDI device) in the INPUT and select "loopMIDI Port" in the OUTPUT, so that the signal from the Bluetooth MIDI Mapped to the loopMIDI Port; similarly, you can select "loopMIDI Port" in the INPUT, and select "DOREMiDi" (Bluetooth MIDI device) in the OUTPUT, so that the MIDI signal of the computer is output to the Bluetooth MIDI<br>
![](https://gitee.com/huangxd/imges/raw/master/pycharm/f4nXZs.png)
![](https://gitee.com/huangxd/imges/raw/master/pycharm/uIgIcQ.png)

5. Finally, open chordetect, select "loopMIDI Port" as input/output, and you can use it
![](https://gitee.com/huangxd/imges/raw/master/pycharm/HEmBwn.png)

### Mac

1. Download software [M2B Connect](https://apps.apple.com/cn/app/m2b-connect/id1492802306)
![](https://gitee.com/huangxd/imges/raw/master/pycharm/9DE3B12A-8DF0-4B12-BBA6-472CEEC83C31.png)
   
2. Open the Bluetooth MIDI configuration of M2B Connect
![](https://gitee.com/huangxd/imges/raw/master/pycharm/8DE18B2C-F3E4-47C0-847C-4D727A85A8BE.png)

3. Connect the corresponding MIDI device
![](https://gitee.com/huangxd/imges/raw/master/pycharm/7823E12F-0EF4-4857-90D5-BD3F4CD395E8.png)

4. Please do not use Safari browser to open chordetect, due to security reasons, Safari has closed the Web MIDI API
![](https://gitee.com/huangxd/imges/raw/master/pycharm/49BD1B4F-BBCD-411D-A941-C450F0A068E7.png)

5. Use Chrome browser to open chordetect, it can be used normally (please test other browsers by yourself)
![](https://gitee.com/huangxd/imges/raw/master/pycharm/9581061E-84DA-487C-9D2C-C574C0DB7736.png)

### iOS

### Android

## Using instructional videos

