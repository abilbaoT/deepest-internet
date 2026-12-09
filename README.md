# deepest-internet

Pequeño experimento en Python para rastrear ensayos y textos largos en la web independiente y antigua (*small web*), traducirlos al español respetando un glosario filosófico y, opcionalmente, maquetarlos en PDF con Typst.

El proyecto no reinventa nada: simplemente conecta varias herramientas y servicios abiertos existentes en un flujo sencillo por si te apetece probarlo o adaptarlo a tus propios temas.

## Qué herramientas reutiliza

- **[Wiby](https://wiby.me/)** y **[Marginalia Search](https://marginalia-search.com/)**: motores de búsqueda centrados en páginas personales, blogs minimalistas y webs clásicas.
- **[Wayback Machine (Internet Archive)](https://web.archive.org/)**: rescate automático cuando un enlace descubierto está caído en la web viva.
- **`requests` + `BeautifulSoup`**: descarga de HTML (incluyendo `<frameset>` de los años 90), limpieza básica y filtrado heurístico para descartar portadas, índices o páginas comerciales.
- **Traducción automática + glosario**: traduce bloques de texto al español (Google Translate GTX con respaldo en `MyMemoryTranslator` vía `deep-translator`) aplicando antes `glossary.json` para proteger términos filosóficos y esotéricos.
- **[Typst](https://typst.app/) + [`@preview/droplet`](https://typst.app/universe/package/droplet)**: compilación opcional de cualquier ensayo guardado en Markdown a un cuaderno PDF en A5.

## Requisitos

- Python 3.10 o superior.
- Conexión a internet (para consultar Wiby/Marginalia, descargar páginas, traducir y descargar `@preview/droplet` la primera vez que se compila un PDF).

## Instalación

```bash
git clone https://github.com/abilbaoT/deepest-internet.git
cd deepest-internet

python -m venv .venv
```

Activa el entorno virtual e instala las dependencias:

```powershell
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```bash
# Linux / macOS
source .venv/bin/activate
pip install -r requirements.txt
```

### Variable de entorno opcional

Por defecto `scout.py` consulta la API pública de **Wiby**. Si dispones de una clave de **Marginalia Search API v2**, puedes definir `MARGINALIA_API_KEY` y se usará como motor principal (con respaldo automático en Wiby si falla):

```powershell
# PowerShell
$env:MARGINALIA_API_KEY="tu_clave"
```

```bash
# Bash / Zsh
export MARGINALIA_API_KEY="tu_clave"
```

## Uso

### 1. Explorar y traducir ensayos (`scout.py`)

Explorar una semilla aleatoria de `seeds.json`:

```bash
python scout.py
```

Buscar una o varias semillas concretas:

```bash
python scout.py "gnosticism" "hauntology"
```

Combinar dos semillas de categorías distintas de `seeds.json`:

```bash
python scout.py --collide
```

Otras opciones útiles:

- `-r N`, `--random N`: número de semillas aleatorias a explorar si no pasas argumentos (por defecto `1`).
- `-c N`, `--count N`: máximo de candidatos o enlaces salientes a analizar por semilla (por defecto `5`).
- `--translate-existing`: traduce archivos `.md` previos dentro de `readings/` que aún estén solo en inglés.

**Exploración encadenada:** los resultados se guardan en `readings/<semilla>/` junto con `_links_para_explorar.md` y `_visited.json`. Si vuelves a ejecutar `scout.py` con la misma semilla, en lugar de buscar desde cero seguirá tirando del hilo por los enlaces salientes pendientes (y recurrirá a Wayback Machine si alguno está caído).

### 2. Maquetar un ensayo a PDF (`publish.py`)

Cualquier archivo `.md` generado en `readings/` se puede compilar a PDF editorial:

```bash
python publish.py "readings/<semilla>/<ensayo>.md"
```

Esto generará el fuente `.typ` y el `.pdf` resultante dentro de `published/`.

### 3. Curaduría asistida con agente (opcional)

El repositorio incluye una skill en `.agents/skills/curate-essay/SKILL.md` por si usas un agente de código para revisar la traducción automática contra el texto original en inglés, limpiar restos de scraping, añadir nota de licencia y lanzar `publish.py`.

## Personalización

- **`seeds.json`**: edita o añade tus propias categorías y términos de búsqueda.
- **`glossary.json`**: añade pares `"término en inglés": "traducción protegida"` para preservar vocabulario técnico antes de traducir.

## Estructura del repositorio

```text
.
├── scout.py                            # Buscador, filtro, rescate Wayback y traductor
├── publish.py                          # Maquetador Markdown -> Typst -> PDF
├── seeds.json                          # Semillas temáticas de partida
├── glossary.json                       # Glosario filosófico/esotérico protegido
├── requirements.txt                    # Dependencias de Python
├── INSTRUCTIONS.md                     # Notas de desarrollo por fases
├── .agents/skills/curate-essay/        # Skill opcional para curaduría con agente
├── readings/                           # (Generada en local, ignorada por git)
└── published/                          # (Generada en local, ignorada por git)
```

## Notas y limitaciones

- **Traducción automática:** la salida inicial de `scout.py` sirve como borrador legible; conviene revisarla si quieres publicarla o leerla con rigor.
- **Heurísticas de filtrado:** `scout.py` filtra por longitud mínima, párrafos largos, densidad de enlaces y frases comerciales, pero ocasionalmente puede colarse alguna página con ruido de scraping.
- **Derechos de autor:** los textos rescatados pertenecen a sus autores y sitios originales. Comprueba su licencia antes de redistribuir traducciones completas.

## Licencia

Distribuido bajo licencia [MIT](LICENSE).
