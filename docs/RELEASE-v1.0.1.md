# OptContest A2 v1.0.1

La entrega de consola para Windows 11 x64 tiene un límite de **60 segundos de reloj**. La búsqueda se detiene a partir de los **59 segundos** para dejar margen al arranque y al cierre. El programa imprime el Fmed, los segundos de CPU consumidos y la mejor secuencia encontrada, en ese orden.

Descarga [optcontestA2.zip](https://github.com/Joseleelsuper/OptContest/releases/download/v1.0.1/optcontestA2.zip), extráelo y coloca `test.txt` junto a `optcontestA2.exe`. Ejecuta el programa sin argumentos desde esa carpeta. El ZIP incluye el ejecutable, las fuentes y `leeme.txt`.

El algoritmo sigue siendo Iterated Greedy r400, con un hilo, destrucción de seis órdenes y temperatura del 1 % del coste inicial. Los experimentos de selección usaron 57 segundos de CPU y están en `optcontest-resultados.zip`. Las sumas de los dos ZIP están en `SHA256SUMS.txt`.

En Windows 11 x64, las cinco ejecuciones normales tardaron entre 59,035 y 59,346 s de reloj. Al compartir un núcleo lógico con otro proceso, el programa devolvió la solución en 59,618 s de reloj y consumió 27,531 s de CPU. Se verificaron la secuencia y el Fmed de las seis ejecuciones.

[Instrucciones](https://github.com/Joseleelsuper/OptContest/blob/v1.0.1/docs/ENTREGA.md) · [Mediciones de entrega](https://github.com/Joseleelsuper/OptContest/blob/v1.0.1/docs/DELIVERY-CHECK.json)
