# Entrega gráfica del equipo A2

La aplicación para Windows 11 x64 se distribuye en `optcontestA2.zip`. [Release v1.1.1](https://github.com/Joseleelsuper/OptContest/releases/tag/v1.1.1) · [Instancia de prueba de 75 órdenes y 20 máquinas](https://github.com/Joseleelsuper/OptContest/releases/download/v1.1.1/test.txt)

## Uso gráfico

1. Extrae el ZIP y coloca `test.txt` junto a `optcontestA2.exe`.
2. Abre el ejecutable con doble clic y pulsa **Optimizar**. Con **Abrir TXT…** puedes elegir otra instancia.
3. Consulta el Fmed, la CPU consumida por la búsqueda y la secuencia. La ventana conserva el resultado al terminar.

El límite es de 60 s de reloj desde que pulsas **Optimizar**. La búsqueda se detiene a partir de los 59 s para dejar margen a la actualización final de la ventana.

## Evaluación automática

El mismo ejecutable entra en modo automático si se redirige o captura su salida estándar. Lee `test.txt` del directorio de trabajo, busca hasta el corte de reloj y devuelve tres líneas en este orden. En PowerShell puedes reproducirlo desde la carpeta del ejecutable:

```powershell
.\optcontestA2.exe | Out-Host
```

1. **Fmed**, suma de finalizaciones en la última máquina dividida entre el número de órdenes.
2. **CPU**, segundos de CPU del proceso incluidos arranque e inicialización.
3. **Secuencia**, todas las órdenes numeradas desde uno y separadas por espacios.

## Archivos y compilación

El ZIP contiene `optcontestA2.exe`, `leeme.txt`, la licencia y las fuentes de `gui/` y `solvers/cpp/`. El ejecutable funciona con las bibliotecas de Windows. La instancia de prueba se descarga por separado para que el evaluador pueda proporcionar su propio `test.txt`.

Para reconstruir el ejecutable desde el ZIP, abre PowerShell en la carpeta extraída y usa GCC/MinGW x64 con C++20:

```powershell
windres -I gui -i gui/app.rc -O coff -o app.o
g++ -std=c++20 -O3 -DNDEBUG -static-libgcc -static-libstdc++ -D_WIN32_WINNT=0x0A00 -static -municode -mwindows gui/main.cpp app.o -o optcontestA2.exe -lcomctl32 -lcomdlg32 -lgdi32
```
