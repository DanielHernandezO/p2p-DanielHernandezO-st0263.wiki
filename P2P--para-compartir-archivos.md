# Info de la materia: st0263[Topicos en telematica]
**Estudiante:** Daniel Andres Hernandez Oyola, dahernando@eafit.edu.co

**Profesor:** Juan Carlos Montoya, jcmontoy@eafit.edu.co

# P2P para compartir archivos

Durante este proyecto, se diseñó la estructura de un nodo destinado a la creación de una red descentralizada peer-to-peer con el propósito de intercambiar de archivos. Se explicará su funcionamiento a través de la interacción entre dos peers; sin embargo, es importante destacar que más peers pueden unirse a la red siguiendo el mismo patrón de comportamiento.

# Diagrama C4
![C4P2P](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/9951e686-e1ba-4b8e-8ec9-0dce7440d6e4)

frameworks usados:
- gingonic: maneja la concurrencia internamente con el uso de gorutines

**Note:** se usaron operaciones de Mutex para bloquear hilos cuando se accede a operaciones de escritura o lectura en CPU para evitar conflictos

Para los servicios desarrollados en go se siguio las pautas de la arquitectura hexagonal y para el servicio desarrollado en python no se siguio una arquitectura especifica.
## Arquitectura hexagonal
![image](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/2dc79677-c8f4-431c-b642-fcb8464dd0a6)

# Secuencia de los flujos
## Join
En el flujo del join un peer trata de unirse a la reed mediante algun peer que ya conoce y funciona de la siguiente manera

![JoinP2P](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/9ab034a6-a274-41c2-bcd6-b473e344e566)

## Post Files
El flujo del post file permite al usuario almacenar los archivos que tiene disponible 

![PostFilesP2P](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/b082b546-9b5d-4358-9ad4-f4938d1879fb)

## Fetch
El flujo del fetch tiene como proposito almacenar en un log la lista de peers dispinibles en la red y actualizar la lista del peer, eventualmente puede darse el caso que la topologia sea un grafo completo.

![Fetch](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/96540aa9-b5d9-4108-bac8-9616c3e73525)

## Search
El flujo del search se encarga de buscar el archivo en los que esta ofreciendo el peer y si lo encuentra lo publica en la cola con la ip y el puerto de quien lo solicito. Ademas, este flujo hace el flooding de la peticion a los demas peers.

![SearchP2P](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/a084c6d6-ca96-4f34-ae14-6c91c109a5bd)

**Nota:** cada cliente agrega un id unico que incluye la ip para que el serach pueda validar si ya proceso la peticion y evitar loops

## Download
El flujo del download se encarga de tomar las epticiones encoladas en la cola y procesarlas al enviar el archivo a los otros peers que lo solicitaron.

![Download](https://github.com/DanielHernandezO/p2p-DanielHernandezO-st0263/assets/54194477/f9607c03-8ddd-4360-abce-d3a6de31688b)

# Aspectos a mejorar
- Implementar el boostrap de los servidores y del cliente usando docker para no tener un script dependiente.
- La interaccion con el usuario porque se puede dar el caso en que se le diga que se esta descargando el archivo pero ya se descargo o que no se pudo desargar por algun problema con el peer que lo contiene
- Logs
