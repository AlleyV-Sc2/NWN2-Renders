# NWN2-Renders

Renders de los modelos de Neverwinter Nights 2 (placeables), para usarlos en mapas de BG con GateForge.

- **18.374 imágenes** de **2.301 modelos**, en **702 carpetas**.
- Cada carpeta junta todas las variaciones de un mismo grupo (por ejemplo, `PLC_BC_HouseRW` tiene de `HouseRW01` a `HouseRW14`).
- Cada modelo tiene **8 imágenes** (unos pocos, 7), de `_00` a `_07`: el mismo modelo girado de 45 en 45 grados. La luz no se mueve, así que la sombra cae siempre hacia el mismo lado.
- [`grupos.csv`](grupos.csv): qué modelos hay en cada carpeta.
- `_diagnosticos/`: el informe de render de cada modelo (texturas que cargó o le faltaron).
- `errores.txt` y `texturas_faltan.txt`: modelos que no se pudieron renderizar y texturas que faltaban.

## Renders custom

En [`NWN2-Render-Custom/`](NWN2-Render-Custom) están las versiones recoloreadas por AlleyV: **960 imágenes** de **120 modelos**, en **23 carpetas**.

- Casas de familia: una carpeta por tipo de edificio y color (`PLC_BC_HouseRW_BLUE`, `PLC_BC_Estate_Jade`, `PLC_BC_Gazebo_White`…). Colores: `BLUE`, `Jade`, `RED`, `Royal`, `Royal1` y `White`. De `HouseRW12`, `13` y `14` no hay versión `BLUE`.
- Además: carros de mercader (`PLC_MC_MERCHWAGON_RE`), `PLC_BC_HOLLOW_Green`, `PLC_BC_MiCasa01`, `PLC_BC_Sunken1` y `Templo_de_Milil`.
- `_diagnosticos/` y `_texturas_limpias/`: informes de render y la textura que limpió el script de render.

Catálogo con miniaturas (hojas de contacto): repositorio Heartgate, `inventarios/catalogo-nwn2.zip`.
