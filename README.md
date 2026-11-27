# 🌕 Luna de Lobos

Repartidor de roles secretos para jugar a los hombres lobo en persona. El narrador es una persona real; la app solo asigna y entrega los roles.

**Jugar:** https://vichuge.github.io/luna-de-lobos/

## Sala en vivo (recomendado)

1. El narrador abre la página y toca **Crear sala**. Aparece un código de 4 letras.
2. Los demás abren la misma página en su celular, tocan **Unirme**, escriben el código y su nombre.
3. El narrador ve quién entró, elige los roles (o toca **Sugerir**) y toca **Repartir roles**.
4. A cada jugador le aparece su carta; la toca para ver su rol en secreto.

- **Repartir de nuevo** manda roles nuevos a todos para otra partida.
- Si alguien recarga la página o se le va la señal, se reconecta solo y conserva su rol.
- El narrador puede sacar jugadores con ✕.
- El celular del narrador es la sala: debe mantener la página abierta mientras se reparte.

## Modo con links

Desde el inicio, **Repartir con links por WhatsApp**: el narrador escribe los nombres y manda a cada quien un link con su rol. No necesita que todos estén conectados al mismo tiempo.

## Detalles técnicos

- Un solo `index.html`, sin backend propio: funciona en GitHub Pages.
- Las salas usan [PeerJS](https://peerjs.com/) (WebRTC) con su servidor público gratuito para conectar los celulares.
- Todo se guarda en el navegador (localStorage).

Roles: Lobo, Aldeano, Vidente, Bruja, Cazador, Cupido, Niña curiosa, Protector y Anciano.
