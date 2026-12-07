# 1. Servidor DHCP en Windows Server y en Ubuntu

## Entorno

- VirtualBox, con las máquinas en red interna.
- Windows Server con el rol DHCP y un cliente Windows.
- Ubuntu con isc-dhcp-server, montado en pareja.

## Windows Server

El servidor tenía IP fija (`10.0.81.80`) y el cliente Windows estaba en la misma red interna de VirtualBox. Instalé el rol DHCP desde el Administrador del servidor y creé un ámbito nuevo, `Practica-DHCP`.

Primero, el rango que reparte el servidor:

![Rango de direcciones del ámbito](capturas/01-ambito-rango.png)

Añadí una **exclusión** con la `10.0.81.84`, para que no se la diera a cualquier equipo:

![Exclusión de una IP del reparto](capturas/01-ambito-exclusion.png)

Puse una concesión de 8 días, que es lo habitual en una red de equipos de sobremesa:

![Duración de la concesión](capturas/01-ambito-concesion.png)

Y como opciones del ámbito la puerta de enlace (`10.0.0.1`) y los servidores DNS:

![Servidores DNS que recibirán los clientes](capturas/01-ambito-dns.png)

En el cliente quité la IP fija y lo dejé en automático:

![Cliente configurado para obtener la IP automáticamente](capturas/01-cliente-automatico.png)

Con `ipconfig /release` y `ipconfig /renew` el cliente pidió una dirección nueva, y en `ipconfig /all` se ve todo lo que le ha dado el servidor: IP del rango, máscara, puerta de enlace, servidor DHCP, DNS y las fechas de la concesión:

![ipconfig /all en el cliente con la configuración recibida por DHCP](capturas/01-cliente-ipconfig-all.png)

### Reserva

Para que el cliente recibiera siempre la misma IP, creé una **reserva** con su dirección MAC (sin guiones):

![Reserva para el cliente con su MAC](capturas/01-reserva-nueva.png)

Después de `release` y `renew`, el cliente pasó a tener la `10.0.81.84`:

![El cliente recibe la IP reservada](capturas/01-reserva-renew.png)

Y en las concesiones del servidor aparece como "Reserva (activa)":

![Concesión del cliente marcada como reserva activa](capturas/01-concesiones.png)

Problemas que me encontré y cómo los resolví:

- **El cliente cogía una 169.254.x.x (APIPA).** No le llegaba respuesta del servidor: revisé que las dos máquinas estuvieran en la misma red interna de VirtualBox y que el ámbito estuviera activado.
- **El ámbito tenía una flecha roja.** Estaba desactivado; clic derecho y Activar.
- **El servidor no respondía al ping.** Al estar en una red interna, Windows la marca como pública y el firewall bloquea ICMP. Habilité la regla de eco ICMPv4 desde PowerShell.
- **El cliente recibía la IP del router de casa.** El adaptador estaba en modo puente o NAT, así que el DHCP real contestaba antes. Lo pasé a red interna.
- **La reserva no se aplicaba.** La MAC tiene que ir sin guiones, y hay que hacer `release` antes de `renew` porque si el cliente ya tiene una concesión la conserva.

## Ubuntu con isc-dhcp-server

En pareja, montamos el mismo servicio en Ubuntu:

```bash
sudo apt install isc-dhcp-server
# IP fija del servidor en netplan y sudo netplan apply
# Interfaz en la que escucha, en /etc/default/isc-dhcp-server:
INTERFACESv4="enp0s3"
```

En `/etc/dhcp/dhcpd.conf` definimos la subred con su rango, puerta de enlace, DNS, concesiones de 10 minutos y una reserva por MAC para el equipo del compañero. Después `sudo systemctl restart isc-dhcp-server`.

## Diagnóstico de casos típicos

| Caso | Qué pasa en DHCP | Qué haría |
|---|---|---|
| Conflicto de IP entre un portátil nuevo y un PC | El cliente detecta que la IP ya está en uso y manda un DHCPDECLINE | Ver si hay una IP fija dentro del rango y añadir la exclusión, o pasar ese equipo a dinámico |
| Los móviles reciben una puerta de enlace y un DNS desconocidos | Hay otro dispositivo respondiendo con un DHCPOFFER que no es el nuestro | Localizar el dispositivo (un router o un móvil compartiendo conexión) y desconectarlo |
| Un cliente se queda con 169.254.x.x | Envía DHCPDISCOVER pero nadie le contesta | Revisar cable o Wi-Fi y que el servicio esté en marcha |
| Se acaban las direcciones | 60 equipos para 30 IPs con concesiones de 8 días | Ampliar el rango o acortar las concesiones |
