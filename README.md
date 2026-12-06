# The PrimeGame · v5.0

Juego de encaje tranquilo con cuatro piezas. Selena aportó el arte y los sonidos del tablero y de la pantalla final.

## Abrir y jugar

1. En Unity Hub, añade la carpeta `ThePrimeGame`, que contiene `Assets`, `Packages` y `ProjectSettings`.
2. Ábrela con **Unity 6000.3.0f1** y espera a que termine de importar los paquetes.
3. Abre `Assets/Scenes/Level1.unity` y pulsa **Play**. La interfaz se genera al iniciar el juego.

Si extraes el proyecto en otro lugar, usa una ruta corta, por ejemplo `C:\UnityProjects\ThePrimeGame`.

## Cómo se juega

Coloca cada bloque sobre el destino que tiene el mismo número. El azul (1) va abajo, el menta (2) en medio, el crema (3) arriba y el coral (4) a la derecha. Puedes colocarlos en cualquier orden. Al terminar aparece «¡Lo construiste!» con una insignia y una campanilla. **Jugar otra vez** reinicia la partida y **Ver mi construcción** cierra el panel y deja la figura armada.

- **Ratón o pantalla táctil:** arrastra y suelta. También puedes pulsar una pieza y después su destino.
- **Teclado:** Tab / Mayús+Tab o flechas para recorrer controles; Enter o Espacio para activarlos. Los números 1–4 seleccionan una pieza.
- **H / Ayuda:** resalta el destino de una pieza pendiente. Con las animaciones activadas, una mano señala el hueco.
- **M / Sonido:** activa o desactiva el audio.
- **R / Reiniciar:** vuelve a empezar; si hay progreso, pide confirmación.
- **Esc:** cancela la selección o cierra el diálogo.
- **Animaciones:** permite desactivar la mano guía, el destello y los movimientos de encaje y retorno. La ayuda conserva el contorno y el texto. La preferencia y el silencio se conservan entre sesiones.

Cuando la pieza llega a su hueco, el destello reproduce ocho fotogramas a 12 fps una sola vez.

## Compilar

- **Windows:** en el Editor, selecciona **The PrimeGame → Build for Windows**. Para distribuir el juego, comprime todos los archivos de `Builds/Windows` y extrae el ZIP antes de ejecutar `ThePrimeGame.exe`.
- **WebGL:** con el módulo **WebGL Build Support** instalado para el Editor, selecciona **The PrimeGame → Build for WebGL**. Sirve `Builds/WebGL` por HTTP o HTTPS. Para usar GitHub Pages, publica el contenido de esa carpeta desde la raíz de la rama de despliegue, junto con un archivo vacío `.nojekyll`.

## Créditos del cierre

Selena creó el panel, la insignia, los iconos, los estados de botón y los tres sonidos cortos de la etapa 5. El arte se dibujó con código y el audio se sintetizó con Python, según el registro del paquete original. Los textos se cargan desde `Spanish.json` y las descripciones de audio permanecen visibles al silenciar el juego.
