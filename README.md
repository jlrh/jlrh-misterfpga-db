# jlrh — Arcade cores para MiSTer (base de datos unificada)

Base de datos única para el **MiSTer Downloader** con **todos** los
cores arcade portados a MiSTer (FPGA) por [**jlrh**](https://github.com/jlrh):
Gaelco, Taito (Seibu) y las familias que se vayan publicando. Al añadir esta
base de datos, tus `.rbf` y `.mra` se instalan y **actualizan solos** desde el
menú *Scripts*.

> ⚠️ **Solo cores + MRA. Aquí NO hay ROMs.** Los `.mra` son recetas; tú aportas
> tus propias ROMs (colócalas en `games/mame/`). Sin las ROMs correctas el core
> no arranca. 👉 **[`ROMS.md`](ROMS.md)** indica el set exacto que espera cada
> core (nombre de zip, variante **merged**, versión **MAME 0.288** y CRC de cada ROM).

> ℹ️ **Un único db por plataforma.** Este repo sustituye a los antiguos db por
> familia (`gaelco-fpga-db`, …). Si ya tenías uno de esos, cambia su `db_url` por
> el de aquí — el Downloader deduplica por hash, así que no vuelves a descargar
> nada.

---

## Cómo instalarlo en tu MiSTer

Añade esta sección a tu `downloader.ini` (en la raíz de la SD):

```ini
[jlrh/jlrh-misterfpga-db]
db_url = https://raw.githubusercontent.com/jlrh/jlrh-misterfpga-db/db/db.json.zip
```

Luego ejecuta `Scripts → update`.

---

## Cores incluidos

Todos validados en hardware real (MiSTer). Nomenclatura estándar
`corename_YYYYMMDD.rbf`. **Esta tabla se genera automáticamente** desde los repos
de familia (`<familia>-fpga`): un core aparece aquí **si y solo si** tiene release
publicada. No se edita a mano.

<!-- CORES:AUTO:START -->

| Juego | Año | Familia | Core (`.rbf`) | MRA |
|-------|-----|---------|---------------|-----|
| Destroyer (FF, Cidelsa, 1980) | 1980 | cidelsa | `ffdestroyer_20260907` | Destroyer (FF, Cidelsa, 1980).mra |
| Altair (FF, Cidelsa, 1981) | 1981 | cidelsa | `ffaltair_20260907` | Altair (FF, Cidelsa, 1981).mra |
| Draco (FF, Cidelsa, 1981) | 1981 | cidelsa | `ffdraco_20260908` | Draco (FF, Cidelsa, 1981).mra |
| Ambush (FF, Tecfri, 1983) | 1983 | tecfri | `ffambush_20261009` | Ambush (FF, Tecfri, 1983).mra |
| Hole Land (FF, Tecfri, 1984) | 1984 | tecfri | `ffholeland_20261010` | Hole Land (FF, Tecfri, 1984).mra |
| Crazy Rally (FF, Tecfri, 1985) | 1985 | tecfri | `ffcrzrally_20261010` | Crazy Rally (FF, Tecfri, 1985).mra |
| Konami GT (FF, Konami, 1985) | 1985 | konami | `ffkonamigt_20261004` | Konami GT (FF, Konami, 1985).mra |
| Empire City 1931 (FF, Seibu, 1986) | 1986 | seibu | `ffempirecity_20260718` | Empire City 1931 (FF, Seibu, 1986).mra |
| WEC Le Mans 24 (FF, Konami, 1986) | 1986 | konami | `ffwecleman_20261001` | WEC Le Mans 24 (FF, Konami, 1986).mra |
| Beyond Kung-Fu (FF, Irem, 1987) (location test) | 1987 | irem | `ffbkungfu_20261107` | Beyond Kung-Fu (FF, Irem, 1987) (location test).mra |
| Guerrilla War (FF, SNK, 1987) | 1987 | snk | `ffgwar_20261006` | Guerrilla War (FF, SNK, 1987).mra |
| Sauro (FF, Tecfri, 1987) | 1987 | tecfri | `ffsauro_20261010` | Sauro (FF, Tecfri, 1987).mra |
| Speed Ball (FF, Tecfri, 1987) | 1987 | tecfri | `ffspeedbal_20261010` | Speed Ball (FF, Tecfri, 1987).mra |
| Tricky Doc (FF, Tecfri, 1987) | 1987 | tecfri | `fftrckydoc_20261010` | Tricky Doc (FF, Tecfri, 1987).mra |
| Chequered Flag (FF, Konami, 1988) | 1988 | konami | `ffcheqflag_20261004` | Chequered Flag (FF, Konami, 1988).mra |
| Dead Angle (FF, Seibu, 1988) | 1988 | seibu | `ffdeadang_20261006` | Dead Angle (FF, Seibu, 1988).mra |
| Hot Chase (FF, Konami, 1988) | 1988 | konami | `ffhotchase_20261002` | Hot Chase (FF, Konami, 1988).mra |
| Music Ball (FF, Tecfri, 1988) | 1988 | tecfri | `ffspeedbal_20261010` | Music Ball (FF, Tecfri, 1988).mra |
| Phelios (FF, Namco, 1988) | 1988 |  | `ffphelios_20261111` | Phelios (FF, Namco, 1988).mra |
| Beast Busters (FF, SNK, 1989) | 1989 | snk | `ffbbusters_20261007` | Beast Busters (FF, SNK, 1989).mra |
| Mechanized Attack (FF, SNK, 1989) | 1989 | snk | `ffmechatt_20261007` | Mechanized Attack (FF, SNK, 1989).mra |
| Altair II (FF, Cidelsa, 198x) | 198? | cidelsa | `ffaltair_20260907` | Altair II (FF, Cidelsa, 198x).mra |
| Hammer Boy (FF, Dinamic-Inder, 1990) | 1990 | inder | `ffmegaphx_20261216` | Hammer Boy (FF, Dinamic-Inder, 1990).mra |
| Over Drive (FF, Konami, 1990) | 1990 | konami | `ffoverdriv_20261004` | Over Drive (FF, Konami, 1990).mra |
| Big Karnak (FF, Gaelco, 1991) | 1991 | gaelco | `ffbigkarnk_20260901` | Big Karnak (FF, Gaelco, 1991).mra |
| Detana!! Twin Bee (FF, Japan ver J, Konami, 1991) | 1991 | konami | `ffblswhstl_20260926` | Detana!! Twin Bee (FF, Japan ver J, Konami, 1991).mra |
| Mega Phoenix (FF, Dinamic-Inder, 1991) | 1991 | inder | `ffmegaphx_20261216` | Mega Phoenix (FF, Dinamic-Inder, 1991).mra |
| Xexex (FF ver EAA) | 1991 | konami | `ffxexex_20260930` | Xexex (FF ver EAA).mra |
| Wild West C.O.W.-Boys of Moo Mesa (FF, Konami, 1992) | 1992 | konami | `ffmoomesa_20260728` | Wild West C.O.W.-Boys of Moo Mesa (FF, Konami, 1992).mra |
| YoYo Spell (prototype) (FF, Inder, 1992) | 1992 | inder | `ffmegaphx_20261216` | YoYo Spell (prototype) (FF, Inder, 1992).mra |
| Glass (FF, Gaelco, 1993) | 1993 | gaelco | `ffglass_20260917` | Glass (FF, Gaelco, 1993).mra |
| Martial Champion (FF ver EAB) | 1993 | konami | `ffmtlchamp_20260904` | Martial Champion (FF ver EAB).mra |
| Mystic Warriors (FF ver EAA) | 1993 | konami | `ffmystwarr_20260911` | Mystic Warriors (FF ver EAA).mra |
| Shadow Force (FF, Technos, 1993) | 1993 | technos | `ffshadfrce_20261005` | Shadow Force (FF, Technos, 1993).mra |
| Alligator Hunt (FF, Gaelco, 1994) | 1994 | gaelco | `ffaligator_20260918` | Alligator Hunt (FF, Gaelco, 1994).mra |
| TH Strikes Back (FF, Gaelco, 1994) | 1994 | gaelco | `ffthoop2_20260917` | TH Strikes Back (FF, Gaelco, 1994).mra |
| Biomechanical Toy (FF, Gaelco, 1995) | 1995 | gaelco | `ffbiomtoy_20260918` | Biomechanical Toy (FF, Gaelco, 1995).mra |
| Midnight Run - Road Fighter 2 (FF, Konami, 1995) | 1995 | konami | `ffmidnrun_20261115` | Midnight Run - Road Fighter 2 (FF, Konami, 1995).mra |
| Midnight Run - Road Fighter 2 CRT 480i (FF, Konami, 1995) | 1995 | konami | `ffmidnrunsd_20261116` | Midnight Run - Road Fighter 2 CRT 480i (FF, Konami, 1995).mra |
| World Rally 2 (FF, Gaelco, 1995) | 1995 | gaelco | `ffwrally2_20261117` | World Rally 2 (FF, Gaelco, 1995).mra |
| GTI Club (FF, Konami, 1996) | 1996 | konami | `ffgticlub_20261113` | GTI Club (FF, Konami, 1996).mra |
| GTI Club CRT 480i (FF, Konami, 1996) | 1996 | konami | `ffgticlubsd_20261116` | GTI Club CRT 480i (FF, Konami, 1996).mra |
| Jet Wave (FF, Konami, 1996) | 1996 | konami | `ffjetwave_20261116` | Jet Wave (FF, Konami, 1996).mra |
| Jet Wave CRT 480i (FF, Konami, 1996) | 1996 | konami | `ffjetwavesd_20261116` | Jet Wave CRT 480i (FF, Konami, 1996).mra |
| Winding Heat (FF, Konami, 1996) | 1996 | konami | `ffmidnrun_20261115` | Winding Heat (FF, Konami, 1996).mra |
| Winding Heat CRT 480i (FF, Konami, 1996) | 1996 | konami | `ffmidnrunsd_20261116` | Winding Heat CRT 480i (FF, Konami, 1996).mra |
| Operation Thunder Hurricane (FF, Konami, 1997) | 1997 | konami | `ffgticlub_20261113` | Operation Thunder Hurricane (FF, Konami, 1997).mra |
| Operation Thunder Hurricane CRT 480i (FF, Konami, 1997) | 1997 | konami | `ffgticlubsd_20261116` | Operation Thunder Hurricane CRT 480i (FF, Konami, 1997).mra |
| Solar Assault (FF, Konami, 1997) | 1997 | konami | `ffgticlub_20261113` | Solar Assault (FF, Konami, 1997).mra |
| Solar Assault CRT 480i (FF, Konami, 1997) | 1997 | konami | `ffgticlubsd_20261116` | Solar Assault CRT 480i (FF, Konami, 1997).mra |
| Aero Fighters (FF, Video System, 1992) |  |  | `ffaerofgt_20260917` | Aero Fighters (FF, Video System, 1992).mra |
| After the War (FF, Dinamic-Inder, 1991) | 1991 | inder | `ffmegaphx_20261216` | After the War (FF, Dinamic-Inder, 1991).mra |
| Asterix (FF ver EAD) |  | konami | `ffasterix_20260929` | Asterix (FF ver EAD).mra |
| Operation Wolf (FF, World, rev 2, set 1) |  | taito | `ffopwolf_20260718` | Operation Wolf (FF, World, rev 2, set 1).mra |
| Squash (FF, Gaelco, 1992) |  |  | `ffsquash_20260918` | Squash (FF, Gaelco, 1992).mra |
| Sunset Riders (FF 2 Players ver EBD) |  | konami | `ffssriders_20260831` | Sunset Riders (FF 2 Players ver EBD).mra |
| Sunset Riders (FF 4 Players ver EAC) |  | konami | `ffssriders_20260831` | Sunset Riders (FF 4 Players ver EAC).mra |
| Thunder Hoop (FF, Gaelco, 1992) |  |  | `ffthoop_20260901` | Thunder Hoop (FF, Gaelco, 1992).mra |
| World Rally Championship (FF, Gaelco, 1993, checksum 3873) |  | gaelco | `ffwrally_20260918` | World Rally Championship (FF, Gaelco, 1993, checksum 3873).mra |
| World Rally Championship (FF, Gaelco, 1993, checksum DE0D) |  | gaelco | `ffwrally_20260918` | World Rally Championship (FF, Gaelco, 1993, checksum DE0D).mra |

<!-- CORES:AUTO:END -->

> **World Rally Championship** viene en **dos variantes**, que se distinguen por el *checksum* que el
> juego muestra al arrancar. Ambas usan el **mismo `.rbf`**; solo cambia la ROM:
> - **checksum DE0D** — coche con **4 faros** en la presentación (set `wrally`).
> - **checksum 3873** — coche con **2 faros** (set `wrallyc`).
>
> Las dos salen del mismo **`wrally.zip`** (romset **MAME 0.288 merged**, que trae el parent y sus clones).

> **Xexex** viene en **cuatro versiones regionales** con el **mismo `.rbf`**: la principal
> `Xexex (FF ver EAA)` (Europa) en `_Arcade/`, y en `_Arcade/_alternatives/_Xexex/` las otras tres:
> `Orius (FF ver UAA)` (EE. UU.), `Xexex (FF ver AAA)` (Asia) y `Xexex (FF ver JAA)` (Japón).
>
> Las cuatro usan el mismo **`xexex.zip`** (romset **MAME 0.288 merged**). Ver [`ROMS.md`](ROMS.md).

> **Shadow Force** viene en **dos versiones** con el **mismo `.rbf`**: la mundial
> `Shadow Force (FF, Technos, 1993)` en `_Arcade/`, y la japonesa
> `Shadow Force - Henshin Ninja (FF, Technos, 1993, Japan v2)` en `_Arcade/_alternatives/_Shadow Force/`.
>
> Las dos usan el mismo **`shadfrce.zip`** (romset **merged**). Ver [`ROMS.md`](ROMS.md).

> **Tecfri**: Ambush, Hole Land, Crazy Rally, Speed Ball, Tricky Doc y Sauro traen sus clones de MAME en
> `_Arcade/_alternatives/_<Juego>/` (Sea Wolf va en `_Sauro`, del que es clon); Music Ball usa el `.rbf` de Speed Ball.
>
> Cada juego usa el zip **merged** de su parent. Ver [`ROMS.md`](ROMS.md).

---

## Estructura del repositorio

La estructura de carpetas se replica **idéntica** en la SD del MiSTer:

```
_Arcade/
├── *.mra              → _Arcade/ en la SD
├── _alternatives/
│   └── _<Juego>/*.mra → otras versiones del mismo juego (mismo .rbf)
└── cores/
    └── *.rbf          → _Arcade/cores/ en la SD
```

La base de datos (`db/db.json.zip`) la genera **GitHub Actions** en cada push
(ver la pestaña *Actions*). No hay que construirla a mano. El contenido de
`_Arcade/` lo produce el generador `build_misterfpga_db.py` a partir de los
repos de familia — nunca se toca a mano.

---

## Créditos y licencia

Cores construidos sobre **[JTFRAME](https://github.com/jotego/jtframe)** de
**Jose Tejada (jotego)**. Publicados bajo **GPL-3.0** (ver `LICENSE`). El prefijo
`jt` se reserva para los cores oficiales de jotego; estos usan `corename` sin `jt`.

Base de datos generada con la
[plantilla DB de theypsilon](https://github.com/theypsilon/DB-Template_MiSTer).
