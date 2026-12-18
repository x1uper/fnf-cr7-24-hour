# CR7 (SIU) – Port adaptado para x1uper/fnf-cr7-24-hour

Esta carpeta ya está lista para la estructura **actual** del repo  
https://github.com/x1uper/fnf-cr7-24-hour (base limpia con Week 1).

No es el zip original de nocturnal. Aquí los paths coinciden con:
- `iso/characters/`
- `iso/stages/`
- `iso/hud/`
- `iso/songs/`
- `src/stages/`

---

## 1. Copia de archivos nuevos (arrastrar y listo)

Copia estas carpetas/archivos tal cual a la raíz del repo:

```
src/stages/cr7.c
src/stages/cr7.h

iso/characters/cristiano/          ← personaje completo (json + sprites 8bpp)
iso/stages/cr7/                    ← fondo del estadio
iso/songs/cr7/                     ← Inst.ogg + Voices.ogg + week5a.mus.txt
iso/hud/hud1.png                   ← reemplaza el hud1.png actual
iso/hud/hud1.tim                   ← reemplaza el hud1.tim actual (ya tiene el icono de Cristiano en slot 8)
```

**Importante del hud:**  
El `hud1.tim` de este pack ya tiene el icono de Cristiano metido.  
No regeneres el .tim desde el .png viejo o se pierde.

---

## 2. Cambios de código (obligatorios)

Tienes que tocar estos archivos del repo. Abajo tienes los parches exactos.

### 2.1 `src/psx/stage.h`

Busca el enum `StageId` y agrega `StageId_Cr7` **antes** de `StageId_Max`:

```c
typedef enum
{
	StageId_Bopeebo,
	StageId_Fresh,
	StageId_DadBattle,
	StageId_Tutorial,
	
	StageId_Cr7,          // ← AGREGAR ESTA LÍNEA
	
	StageId_Max
} StageId;
```

También agrega el include del stage (cerca de los otros includes de stages si hay, o en stage.c):

En `src/psx/stage.c` (o donde se incluyan los stages) asegúrate de tener:
```c
#include "stages/cr7.h"
```

### 2.2 `src/psx/stagedef_disc1.h`

Agrega esta entrada al final del array (antes del cierre):

```c
	{ //StageId_Cr7
		//Characters
		{"\\CHAR\\BF.CHR;1",        FIXED_DEC(60,1),   FIXED_DEC(100,1)},
		{"\\CHAR\\CRISTIANO.CHR;1", FIXED_DEC(-100,1), FIXED_DEC(100,1)},
		{NULL,                       FIXED_DEC(0,1),    FIXED_DEC(-10,1)},
		
		//Stage background
		Back_Cr7_New,
		
		//Song info
		5, 1,
		XA_Cr7, 0,
		
		StageId_Cr7, 0
	},
```

### 2.3 `src/psx/audio.h`

Agrega al enum `XA_File`:
```c
  XA_Week5A, //WEEK5A.XA
```

Y al enum `XA_Track`:
```c
  //WEEK5A.XA (CR7)
  XA_Cr7,
```

### 2.4 `src/psx/audio_def.h`

Agrega al array `xa_tracks[]`:
```c
	//WEEK5A.XA (CR7)
	{XA_Week5A, XA_LENGTH(8890)}, //XA_Cr7   (≈ 88.9 segundos)
```

Y al array `xa_paths[]` (antes del NULL):
```c
	"\\SONGS\\WEEK5A.MUS;1", //XA_Week5A
```

### 2.5 `src/menu/menu.c` (Freeplay)

Busca la lista de Freeplay y agrega una entrada similar a las de Bopeebo/Fresh.  
Ejemplo típico (ajusta al estilo exacto de tu menu.c):

```c
{"CR7 SIU", StageId_Cr7, StageDiff_Hard},
```

(o con easy/normal/hard si tu freeplay lo soporta así).

### 2.6 `Makefile.tim`

Agrega las reglas del personaje y del stage:

```makefile
	iso/characters/cristiano/main.arc \
	iso/stages/cr7/back.arc \

# Cristiano
iso/characters/cristiano/main.arc: \
	iso/characters/cristiano/idle0.tim \
	iso/characters/cristiano/idle1.tim \
	iso/characters/cristiano/idle2.tim \
	iso/characters/cristiano/left.tim \
	iso/characters/cristiano/down.tim \
	iso/characters/cristiano/up.tim \
	iso/characters/cristiano/right.tim

# Stage CR7
iso/stages/cr7/back.arc: iso/stages/cr7/back0.tim
```

### 2.7 `funkin.xml`

Agrega dentro del `<directory_tree>`:

**Personaje:**
```xml
				<file name = "cristiano.chr" type = "data" source = "iso/characters/cristiano/cristiano.chr"/>
				<file name = "cristiano.arc" type = "data" source = "iso/characters/cristiano/main.arc"/>
```

**Stage:**
```xml
			<dir name = "week5">
				<file name = "back.arc" type = "data" source = "iso/stages/cr7/back.arc"/>
			</dir>
```

**Canciones (charts + XA):**
```xml
				<file name = "5.1e.cht" type = "data" source = "iso/songs/cr7/cr7-easy.cht"/>
				<file name = "5.1n.cht" type = "data" source = "iso/songs/cr7/cr7.cht"/>
				<file name = "5.1h.cht" type = "data" source = "iso/songs/cr7/cr7-hard.cht"/>
```
(y el `.mus`):
```xml
				<file name = "week5a.mus" type = "xa" source = "iso/songs/week5a.mus"/>
```

**Nota:** Los `.cht` los genera tu pipeline de build a partir del json (si tienes el tool de Psych → cht).  
El `week5a.mus.txt` que viene en `iso/songs/cr7/` es el interleave list.

---

## 3. Notas importantes

- El stage carga `\\WEEK5\\BACK.ARC;1` → por eso en funkin.xml va el dir `week5`.
- Health drain en CR7 está más fuerte (100 por nota) en el código original del port. Si quieres el mismo comportamiento hay que tocar `stage.c` (busca el drain).
- El icono de Freeplay usa el de Dad por defecto (no se tocó la hoja de iconos del menú).
- No se portó el video, middlescroll, scripts raros ni el personaje de letras (demasiado grande para VRAM).

---

## 4. Orden recomendado

1. Copia todos los archivos nuevos de esta carpeta.
2. Aplica los 7 cambios de código de arriba.
3. Corre tu pipeline normal (tim → arc → chr → xa → iso).
4. Prueba en emulador.

Si algo no cuadra con tu `menu.c` o con cómo generas los `.cht`, avísame y te lo ajusto al detalle.
