# Monitor ligero 2

Monitor de CPU, RAM, red, disco y procesos con aspecto de consola retro. Un solo archivo, sin instalar nada.

- **Windows 10/11 (64 bits):** abrir `monitor-ligero.exe`.
- **Linux Mint (64 bits):** abrir `monitor-ligero`. Si no abre, en Propiedades → Permisos marcar "Permitir ejecutar".

## Teclas (también se puede hacer clic en la barra inferior)
| Tecla | Acción |
|---|---|
| F2 | Menú de paletas: flechas o ratón para verlas en vivo, Enter acepta, Esc cancela |
| F3 | Intervalo de lectura; se puede escribir otro valor (0.1 a 60 s) |
| F4 | Mostrar u ocultar disco, swap, batería y procesos |
| F5 | Líneas de monitor CRT |
| F11 o Alt+Enter | Pantalla completa o ventana (Esc también vuelve a la ventana) |
| + / - | Tamaño del texto |
| F10 | Salir |

Las preferencias se guardan en `%APPDATA%\monitor-ligero.conf` (Windows) o `~/.config/monitor-ligero.conf` (Linux).

## Compilar
`./compilar.sh` desde Linux genera ambos ejecutables. Necesita rustup y `mingw-w64`.
Para agregar una paleta, sumar una línea en `src/config.rs`.

Tipografía incluida: VT323, licencia SIL OFL (`assets/VT323-LICENCIA-OFL.txt`).
