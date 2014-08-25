1. Descargar el archivo xinput_calibrator_pointercal.sh(**wget https://raw.githubusercontent.com/jotasixto/wvshare_3.2inch-RPi-LCD_V1/master/xinput_calibrator_pointercal.sh**) y copiar en el sistema.
   * Ejecutar los siguientes comandos:
      <br>**sudo cp xinput_calibrator_pointercal.sh /etc/X11/Xsession.d/xinput_calibrator_pointercal.sh**
      <br>**sudo chmod +x /etc/X11/Xsession.d/xinput_calibrator_pointercal.sh**

2. Establecer este como aplicación inicial de escritorio.
   * Editamos el fichero /etc/xdg/lxsession/LXDE/autostart añadiendo la siguiente línea:
      <br>**/bin/sh /etc/X11/Xsession.d/xinput_calibrator_pointercal.sh**