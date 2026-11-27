# 🌕 Luna de Lobos

Repartidor de roles secretos para jugar a los hombres lobo en persona. El narrador es una persona real; la app solo asigna y entrega los roles.

## Cómo se usa

1. El narrador abre la página y escribe los nombres de los jugadores.
2. Elige cuántos hay de cada rol (o toca **Sugerir**).
3. Toca **Repartir roles**: cada jugador recibe un link único (botón **Enviar** → WhatsApp, etc.).
4. Cada quien abre su link y toca la carta para ver su rol en secreto.

El narrador ve la lista completa (difuminada hasta tocar **Mostrar roles**) y una guía con el orden de la noche según los roles en juego.

## Detalles técnicos

- Un solo `index.html`, sin dependencias ni servidor: funciona en GitHub Pages.
- El rol va codificado dentro del link (`#p=…`), así que no se necesita base de datos.
- La partida del narrador se guarda en el navegador (localStorage).

Roles: Lobo, Aldeano, Vidente, Bruja, Cazador, Cupido, Niña curiosa, Protector y Anciano.
