1. Configurar e instalar framebuffer permanentemente en el sistema.
   * Ejecutamos la instalación con el siguiente comando
      <br>**sudo apt-get install xserver-xorg-video-fbdev**
   * Creamos el archivo de configuración /usr/share/X11/xorg.conf.d/99-fbdev.conf con el siguiente contenido:
      <br>**Section "Device"** 
      <br>&nbsp;&nbsp;&nbsp;&nbsp;**Identifier "myfb"**
      <br>&nbsp;&nbsp;&nbsp;&nbsp;**Driver "fbdev"**
      <br>&nbsp;&nbsp;&nbsp;&nbsp;**Option "fbdev" "/dev/fb1"**
      <br>**EndSection**
   * Editamos el archivo /usr/share/X11/xorg.conf.d/99-fbturbo.conf para deshabilitar el buffer por defecto:
      Comentamos la línea:
         <br>**Option "fbdev" "/dev/fb0"**
      <br>Dejando así:
         <br>**#Option "fbdev" "/dev/fb0"**

2. Establecer el autologin al iniciar la raspberry para el usuario pi, en el fichero /etc/inittab:
   * Comentamos la siguiente línea:
      <br>**1:2345:respawn:/sbin/getty 115200 tty1**
   * Pasando a quedar y agregar el método de autologin en otra línea:
      <br>**#1:2345:respawn:/sbin/getty 115200 tty1**
      <br>**1:2345:respawn:/bin/login -f pi tty1 /dev/tty1 2>&1**

3. Establecer la ejecución del entorno gráfico al inicio de la sesión de usuario, editamos le fichero /etc/rc.local:
   * Agregamos las siguientes líneas:
      <br>**#su -l pi -c "env FRAMEBUFFER=/dev/fb1 startx -- -dpi 60 &"**
      <br>**su -l pi -c "env startx -- -dpi 60 &"**