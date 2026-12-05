# OptContest A2 v1.1.1

Esta es la **entrega gráfica del equipo A2** para Windows 11 x64. Usa Iterated Greedy r400 para minimizar Fmed.

- [Descargar optcontestA2.zip](https://github.com/Joseleelsuper/OptContest/releases/download/v1.1.1/optcontestA2.zip)
- [Descargar test.txt](https://github.com/Joseleelsuper/OptContest/releases/download/v1.1.1/test.txt), con 75 órdenes y 20 máquinas

Extrae el ZIP, coloca test.txt junto a optcontestA2.exe y abre el ejecutable con doble clic. Pulsa **Optimizar** para ver el progreso. La búsqueda se detiene a partir de los 59 segundos de reloj, con un límite de 60 s. La ventana conserva el resultado para consultar el Fmed, la CPU y la mejor secuencia.

Para evaluación automática, captura la salida del mismo ejecutable desde la carpeta que contiene test.txt. Devuelve tres líneas con Fmed, segundos de CPU del proceso y secuencia, en ese orden.

La ejecución gráfica de prueba mostró 59,000 s de reloj. Las ejecuciones automáticas terminaron en 59,400 s sin contención inducida y en 59,367 s compartiendo un núcleo lógico con otro proceso. El Fmed se recalculó a partir de las secuencias en los tres casos.

El ZIP contiene el ejecutable, las fuentes y leeme.txt. El archivo optcontest-resultados.zip recoge los experimentos de selección del algoritmo. SHA256SUMS.txt permite comprobar las descargas.

[Instrucciones](https://github.com/Joseleelsuper/OptContest/blob/v1.1.1/docs/ENTREGA.md) · [Mediciones](https://github.com/Joseleelsuper/OptContest/blob/v1.1.1/docs/DELIVERY-CHECK.json)
