# Wake-on-LAN

Plugin trusted oficial de LANCTL. Solo recibe los campos validados necesarios
para emitir un magic packet UDP. No recibe credenciales ni objetos internos del
inventario. Debe habilitarse explícitamente con confianza y el permiso
`network.udp`.


## Repositorio independiente

El código de este plugin se mantiene separado de LANCTL. Para desarrollar en
checkouts hermanos:

```powershell
python -m pip install -e ../lanctl
python -m pip install -r requirements-dev.txt
python -m pytest -q
python tools/build.py
```

La dependencia de desarrollo es el SDK/Core de LANCTL instalado; su código no
se copia a este repositorio. `tools/build.py` genera el paquete en `dist/` y
excluye Git, herramientas, tests y secretos. Para firmarlo, añade
`--signing-key RUTA_A_CLAVE_PRIVADA`, guardando la clave fuera del repositorio.
Los plugins trusted requieren firma y confianza explícita para activarse.

Publica el `.lcp` como artefacto de una versión. El repositorio LANCTL consume
paquetes de versiones concretas, no necesita incluir estas fuentes.
