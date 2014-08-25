Pasos iniciales a seguir para configurar el LCD de 3.2 pulgadas de Wave Share.

1. Copiar el kernel con drivers de la pantalla lcd en el sistema.
   * Descargar el archivo lcd3.2.raspberry-pi.tar.gz(**wget https://github.com/jotasixto/wvshare_3.2inch-RPi-LCD_V1/blob/master/lcd3.2.raspberry-pi.tar.gz?raw=true**) en el sistema raspbian.
   * Ejecutar los siguientes comandos para descomprimir y copiar el kernal:
      <br>**tar xfv raspberry-pi.tar.gz**
      <br>**rm lcd3.2.raspberry-pi.tar.gz**
      <br>**sudo cp -r * /**
      <br>**sudo reboot**

2. Comprobar que funciona correctamente el driver.
   * Ejecutar el escritorio gráfico en la LCD
      <br>**FRAMEBUFFER=/dev/fb1 startx -- -dpi 60**

3. Configurar el driver del puntero táctil.
   * Descargar el archivo xinput-calibrator_0.7.5-1_armhf(**wget https://github.com/jotasixto/wvshare_3.2inch-RPi-LCD_V1/blob/master/xinput-calibrator_0.7.5-1_armhf.deb?raw=true**) en el sistema raspbian.
   * Instalar este driver con el siguiente comando.
      <br>**sudo dpkg -i -B xinput-calibrator_0.7.5-1_armhf.deb**
   * Comprobar que este funciona correctamente ejecutando el siguiente comando, debe de estar ejecutándose(proceso vivo) un startx.
      <br>**DISPLAY=:0.0 xinput_calibrator**
      Como resultado de esta ejecución podemos establecer un archivo de configuración para el puntero táctil,
guardando el resultado en el archivo **/etc/X11/xorg.conf.d/99-calibration.conf**