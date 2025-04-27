This guide is for now only written for Arch based linux distros with the software manager installed. 
Tested on a MSI gf62vr 7rf, i7-7700HQ/16GB/GTX 1060
Very special thanks from @ahitsdavid on Discord

1. Install the Waydroid AUR package
1. In terminal: `sudo waydroid init`
1. Install dependencies: `sudo pacman -S lzip python3 ufw android-tools cage`
1. In terminal: `git clone https://github.com/casualsnek/waydroid_script`
1. Setup and start the Waydroid script
    ```
    cd waydroid_script
    python3 -m venv venv
    venv/bin/pip install -r requirements.txt
    sudo venv/bin/python3 main.py
    Select Android 11, install: gapps smardock and libhoudini (intel opengl traslator) or libndk(amd opengl translator) then press enter
    ```

1. Start the script again: Select "Get Google Device ID to Get Certified"
1. Copy the 19 character number and paste it on [Google Device Registration](https://www.google.com/android/uncertified/?pli=1) (activation may take up to 30 minutes)
1. Download the latest version of [SWEX](https://github.com/Xzandro/sw-exporter/releases/latest)
1. Allow SWEX to run: `chmod +x Summoners-War-Exporter-<version_nr>-linux.AppImage` and start SWEX
1. Regenerate the certificate from SWEX settings then press get cert
1. Start the Waydroid script again to install the cert from SWEX
   1. `sudo venv/bin/python3 main.py install mitm --ca-cert ~/Desktop/Summoners\ War\ Exporter\ Files/cert/ca.pem`

1. Firewall setup:
    ````
    IP Tables / Port forwarding
    sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080
    sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j REDIRECT --to-port 8080
    sudo ip6tables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080
    sudo ip6tables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j REDIRECT --to-port 8080

    sudo ufw allow 67
    sudo ufw allow 53
    sudo ufw allow 8080
    sudo ufw default allow FORWARD 
    ````

1. Waydroid via ADB
    1. Find the waydroid IP: open settings > About phone > IP should be along the lines of 192.168.240.xxx
    1. In terminal: `sudo adb connect DeviceIP:5555`
    1. SWEX will list multiple IPs, (for me it was the IP 192.168.240.1) this gives us: In terminal: `adb shell settings put global http_proxy SWEX_IP:8080`
    1. With SWEX running and the proxy started, start the game with Cage: `cage waydroid -- show-gfull-ui`

If you want to use another appstore (or sideload apps), for example Huawei Appgallery, you can do this by downloading the .APK file and running `sudo waydroid app install <packagename>.apk`

