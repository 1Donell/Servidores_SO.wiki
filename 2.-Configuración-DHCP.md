_En este punto se asume que se ha instalado y configurado el sistema operativo (sea Debian o Ubuntu Server) en VirtualBox._

## 1. Verifica la configuración de red de la máquina virtual

Asegúrate de que la configuración de red de la máquina virtual en VirtualBox esté correctamente configurada para permitir el tráfico de DHCP. La opción más común es utilizar el adaptador en modo "Adaptador Puente" para asegurarte de que la máquina virtual pueda comunicarse adecuadamente con otros dispositivos en la red.

* **Bridged Adapter (Adaptador Puente)**: Este modo permite que la VM actúe como un dispositivo adicional en la red local. Selecciona el adaptador de red físico correcto para el "Bridged Adapter".

## 2. Configura el archivo de configuración del servidor DHCP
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

## 3. Configura las interfaces de red para el DHCP
Edita el archivo _/etc/default/isc-dhcp-server_ y especifica la interfaz de red que utilizará el servidor DHCP. Por ejemplo, si la interfaz es enp0s3:
```bash
INTERFACESv4="enp0s3"
INTERFACESv6=""
```

### ¿Cómo verificar la interfaz de red?
Escribe en la consola `ip a` y verifica la siguiente información. Lo subrayado en verde es la interfaz de red que usa la máquina.

![image](https://github.com/1Donell/Servidores_SO/assets/88102319/26319b0d-479f-4f2a-be41-1bde83fbdf6f)

## 4. Verifica que la interfaz de red esté activa
Asegúrate de que la interfaz de red especificada esté activa y tenga una dirección IP asignada. Puedes verificar esto con el comando:
```bash
ip addr show enp0s3
```

## 5. Reinicia el servicio y verifica su estado
Reinicia el servicio DHCP y verifica su estado para identificar posibles errores:
```bash
sudo systemctl restart isc-dhcp-server.service
sudo systemctl status isc-dhcp-server.service
```

## 6. Verificación del funcionamiento del servicio DHCP en otra máquina virtual
* Asegúrate de que serverManchester esté en la misma red que `serverOslo`. En la configuración de red de VirtualBox, configura el adaptador de red de _serverManchester_ en modo "Bridged Adapter (Adaptador de Red)".

* Por defecto, la instalación de Debian generalmente configura el sistema para obtener una dirección IP a través de DHCP automáticamente. Pero puedes verificarlo y configurarlo manualmente si es necesario.

* En la consola de comandos de serverManchester, edita el archivo de configuración de interfaces de red:
```bash
sudo nano /etc/network/interfaces
```

* Asegúrate de que la configuración para la interfaz de red (generalmente eth0) esté configurada para DHCP. Debería verse algo así:
```bash
auto eth0
iface eth0 inet dhcp
```

* Aplica los cambios reiniciando el servicio de red:
```bash
sudo systemctl restart networking
```

* **Verificar que serverManchester obtiene una IP desde serverOslo:** Usa el siguiente comando para verificar que serverManchester ha recibido una dirección IP del rango configurado en el servidor DHCP (serverOslo):
```bash
ip addr show enp0s3
```
_Deberías ver una dirección IP asignada a eth0 que corresponde al rango configurado en tu servidor DHCP._

* **Probar la conectividad desde serverManchester a serverOslo:** Desde serverManchester, intenta hacer ping a la dirección IP de serverOslo para verificar la conectividad:
```bash
ping <IP-de-serverOslo>
```

**¡Y LISTO, TODO DEBERÍA IR BIEN!**