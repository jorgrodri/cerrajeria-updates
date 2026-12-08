# cerrajeria-updates

Instaladores firmados y `latest.json` del updater de **Cerrajería Mendoza (escritorio)**.

- `latest.json` en la raíz: lo consulta la app al arrancar.
- `windows/x64/`: instalador `.exe` y su `.sig`.

No editar a mano: se genera con `bun tools/publish-updates.ts` desde el repo
[cerrajeria-desktop](https://github.com/jorgrodri/cerrajeria-desktop).
