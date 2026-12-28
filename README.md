# Aster

Navegador web local con Terbrowser dentro. Sin guardar datos en servidores y con máxima personalización mediante HTML.

**Estado: objetivo a largo plazo.** Hoy solo existe este README; no se toca código hasta que Terbrowser esté maduro. Repo: https://github.com/unoangel27-oss/Aster

## Qué será

- **Navegador local:** todo queda en tu máquina; no guarda datos en servidores.
- **Máxima personalización mediante HTML:** la propia interfaz del navegador se construye y se adapta con HTML.
- **Terbrowser dentro:** el motor web y empaquetador de `../Terbrowser/` es el que dibuja y ejecuta.

## Qué NO es Aster

- No es el motor ni la terminal: el motor es Terbrowser y la terminal es Tessel (`../Tessel/`), y **Tessel no entra aquí**.
- No es un producto actual: se implementa mientras el motor se desarrolla y se vuelve producto cuando el ecosistema madure.

## Hoja de ruta

1. Terbrowser maduro: motor que dibuje HTML/CSS/JS nítido y empaquete binarios (hoy).
2. Tessel ejecutando programas embebidos (después).
3. Aster como producto: navegador local con Terbrowser dentro (al final).
