_En este punto se asume que se ha instalado y configurado el sistema operativo (sea Debian o Ubuntu Server) en VirtualBox._

## Verifica la configuración de red de la máquina virtual

Asegúrate de que la configuración de red de la máquina virtual en VirtualBox esté correctamente configurada para permitir el tráfico de DHCP. La opción más común es utilizar el adaptador en modo "Adaptador Puente" para asegurarte de que la máquina virtual pueda comunicarse adecuadamente con otros dispositivos en la red.

* **Bridged Adapter (Adaptador Puente)**: Este modo permite que la VM actúe como un dispositivo adicional en la red local. Selecciona el adaptador de red físico correcto para el "Bridged Adapter".

## Configura el archivo de configuración del servidor DHCP
Asegúrate de que el archivo `/etc/dhcp/dhcpd.conf` esté configurado correctamente. Aquí un ejemplo básico:

```bash
default-lease-time 600;
max-lease-time 7200;

subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.10 192.168.1.50;
    option routers 192.168.1.1;
    option domain-name-servers 192.168.1.1;
    option domain-name "serverDHCP";
    option broadcast-address 192.168.1.255;
}
```

