# Installation
## Windows
Gå in på [Arduinos hemsida](https://www.arduino.cc/en/software/) och ladda ner den senaste versionen. Installera som vanligt.

## Linux (Ubuntu)
Installera **inte** Arduino IDE genom App Center eller snap. Följ istället stegen nedan för att installera AppImage-versionen.

### Installera FUSE2 (krävs för AppImage)
```
sudo apt update
sudo apt install -y libfuse2 wget
```

### Skapa mapp för AppImage-versionen
```
sudo mkdir -p /opt/arduino-ide
cd /opt/arduino-ide
```

### Ladda ner senaste Arduino IDE AppImage
```
sudo wget https://downloads.arduino.cc/arduino-ide/arduino-ide_2.3.6_Linux_64bit.AppImage -O arduino-ide.AppImage
sudo chmod +x arduino-ide.AppImage
```

### Skapa startikon i programmenyn (med --no-sandbox för att undvika Chromium-fel)
```
cat <<EOF | sudo tee /usr/share/applications/arduino-ide.desktop >/dev/null
[Desktop Entry]
Name=Arduino IDE
Comment=Open-source electronics platform
Exec=/opt/arduino-ide/arduino-ide.AppImage --no-sandbox %F
Icon=arduino
Terminal=false
Type=Application
Categories=Development;IDE;Electronics;
EOF
```

### Uppdatera ikon-/menycachen
```
sudo update-desktop-database /usr/share/applications
```

### Ge användaren ägarskap på mappen (så du kan uppdatera AppImage senare)
```
sudo chown -R $USER:$USER /opt/arduino-ide
```
## MacOS
Den hjälp du behöver är bortom vad LiTheEL kan erbjuda, men prova [den här länken](https://docs.arduino.cc/software/ide-v1/tutorials/macOS/). Vaya con dios.

# Inställningar, Arduino Nano
## Välj rätt board
Tools -> Boards -> Arduino AVR Boards -> Arduino Nano
## Välj rätt port
Tools -> Port ->
## Byt processor
Tools -> Processor: "XXXXX" -> ATmega328P (Old Bootloader)

# Inställningar, ESP 32
## Välj rätt board
Ctrl + Shift + B eller Tools -> Boards -> Board manager

Installera senaste versionen av esp32 av Espressif Systems (observera att magnetfunktionerna inte fungerar i versioner efter 2.7.10)

Tools -> Boards -> ESP 32 -> ESP 32 Dev Module
## Välj rätt port
Tools -> Port ->
