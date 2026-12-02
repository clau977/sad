## Paso 1 La avería
Pruebas que se pusieron en rojo:
A4, A4b, A4c, A6c y A8.

Qué miré para encontrarla (orden y lo que vi):
averia.sh lagar, los comprobadores y fw/nftables.conf: había un drop de wan a dmz tras A1 y A4 iba al WAF en 172.16.20.30:8080 en vez de a $TIENDA { 80, 443 }.

Qué estaba mal y por qué rompía esas pruebas:
El drop tiraba del tráfico de la calle a la tienda antes de A4 y A4/DNAT y no apuntaban bien, rompiendo A4 y las pruebas.

Cómo lo arreglé:
Quité el drop, arregle A4 y prerouting hacia $TIENDA { 80, 443 } y aplique con ./lab.sh aplicar.

## Paso 2 El cambio
La regla que he puesto o cambiado (cópiala):
iifname $VPN oifname $DMZ ip saddr $COMERCIAL ip daddr $TIENDA tcp dport 80 accept comment "Defensa: comercial web tienda 80"

En qué tabla y cadena, y por qué ahí:
En inet bodega a forward, porque atraviesa el cortafuegos de VPN a DMZ y solo permite el puerto 80.

Lo que sale en la comprobación:
En ./lab.sh comercial, curl al :80 da la web y al :443 no devuelve nada.

Pruebas del comprobador que cambian, y por qué:
Ninguna, porque el comprobador no evalúa este cambio y no afecta al resto.