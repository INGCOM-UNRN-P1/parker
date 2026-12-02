# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **abi**: parker diff detecta cambios de ABI entre dos entregas de la librería (`c37526f`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`b4fa624`)

### Documentación

- **readme**: actualizar información de contacto (`84b4caf`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`733aff3`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`56b2930`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`5886e8e`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`c4a25c2`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`0155569`)
- **deps**: apuntar yutani a INGCOM-UNRN (`143c9c6`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`ca66cb0`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`2448130`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`e908e22`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`e62e60d`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`3e56ac0`)

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`292e5be`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`370dc61`)
- incorporar manual de uso integral y referencia tecnica (parker) (`d99484b`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`52872f8`)
