# 3. DNS: casos prácticos y seguridad

Actividad de análisis sobre el dominio de un centro (`digitech.cat`) con una subzona para el alumnado (`alumnes.digitech.cat`). Había que identificar qué tecnología o qué ataque hay detrás de cada situación y explicar cómo funciona la delegación y la validación de respuestas.

## Qué hay detrás de cada caso

| Situación | Qué es | Por qué |
|---|---|---|
| El portátil de un usuario recibe una IP nueva del DHCP cada día, pero tiene que seguir siendo accesible por su nombre | DDNS | Actualiza el DNS automáticamente cuando cambia la IP |
| El servidor primario actualiza la zona y el secundario tiene que tener la misma información | Transferencia de zona | Sincroniza los datos entre el primario y el secundario |
| Alguien monta un DNS y un DHCP falsos en una Wi-Fi abierta y te lleva a un banco falso | Pharming | Suplanta servicios de red para redirigir a webs maliciosas |
| Un servidor DNS atacado da respuestas falsas que se copian a otros servidores | Envenenamiento de caché | Se propaga la información falsa que se metió en la caché |

## Delegación de la zona del alumnado

- El servidor primario de `digitech.cat` delega la zona `alumnes.digitech.cat` en su propio servidor primario.
- Ese servidor hace dos papeles: es el primario de su zona, porque administra directamente sus registros, y hace de DNS dinámico para los equipos del alumnado, para registrar y resolver sus IP aunque cambien.

## Un nombre con IP dinámica

Si el DHCP le cambia la IP a un portátil cada día, el registro A de su nombre se queda desactualizado y el nombre deja de funcionar. La solución es DDNS: cada vez que cambia la IP, el registro del DNS se actualiza solo.

## Cómo saber que una respuesta es auténtica

Con DNSSEC. Cada zona firma sus registros (firmas RRSIG) con su clave (DNSKEY), y cada zona padre publica un registro DS con el hash de la clave de la zona hija. Así se puede validar la cadena de confianza desde la raíz hasta la respuesta final:

```
. (raíz) → .cat → digitech.cat → alumnes.digitech.cat
```
