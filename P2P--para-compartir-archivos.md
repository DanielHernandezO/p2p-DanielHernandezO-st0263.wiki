Durante este proyecto, se diseñó la estructura de un nodo destinado a la creación de una red descentralizada peer-to-peer con el propósito de intercambiar de archivos. Se explicará su funcionamiento a través de la interacción entre dos peers; sin embargo, es importante destacar que más peers pueden unirse a la red siguiendo el mismo patrón de comportamiento.

# Diagrama C4
![C4P2P](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/9951e686-e1ba-4b8e-8ec9-0dce7440d6e4)


Para los servicios desarrollados en go se siguio las pautas de la arquitectura hexagonal y para el servicio desarrollado en python no se siguio una arquitectura especifica.
## Arquitectura hexagonal
![image](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/2dc79677-c8f4-431c-b642-fcb8464dd0a6)

# Secuencia de los flujos
## Join
En el flujo del join un peer trata de unirse a la reed mediante algun peer que ya conoce y funciona de la siguiente manera

![join](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/e11d84a6-94d1-4cc9-bf83-a7fb070f0b0a)

## Post Files
El flujo del post file permite al usuario almacenar los archivos que tiene disponible 

![PostFiles](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/14186c06-0e48-4790-b2c1-2e10ccb62b80)

## Fetch
El flujo del fetch tiene como proposito almacenar en un log la lista de peers dispinibles en la red y actualizar la lista del peer, eventualmente puede darse el caso que la topologia sea un grafo completo.

![Fetch](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/96540aa9-b5d9-4108-bac8-9616c3e73525)
