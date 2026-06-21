# Fedora KDE Workstation

Documentación personal para reproducir mi instalación de Fedora 44 KDE Plasma como estación de trabajo principal.

El objetivo es tener un sistema limpio, estable y personalizable para desarrollo, con:

- Fedora KDE Plasma
- NVIDIA
- LUKS
- XFS
- Kitty
- zsh
- Starship
- Git/GitHub
- Java/Gradle para TimePay
- Python/uv/Jupyter para investment-lab

## Estado actual

Sistema base instalado y funcionando:

- Fedora 44 KDE Plasma
- Raíz `/` en XFS
- Cifrado LUKS
- NVIDIA funcionando
- Parche de arranque aplicado para LUKS + NVIDIA quitando Plymouth
- Kitty instalado
- zsh instalado
- Starship instalado
- Tema cyberpunk/TRON inicial aplicado en KDE

## Estructura del repositorio

```text
fedora-kde-workstation/
├── README.md
├── docs/
├── configs/
│   ├── kitty/
│   ├── starship/
│   └── zsh/
├── notes/
├── scripts/
└── backups/
