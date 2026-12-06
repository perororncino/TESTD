# Sistema de orientación vocacional

Aplicación local: Next.js recibe uno o varios certificados PDF, Python extrae y valida las notas,
Scala calcula los perfiles y SWI-Prolog genera las cinco recomendaciones.

## Novedad
- Ahora puedes subir **más de 5 certificados PDF** a la vez (hasta 20 por carga).
- Las materias repetidas entre certificados se combinan automáticamente (promedio).

## Requisitos (Windows)
- Node.js 22.18+ (incluye npm)
- Python 3.10+
- JDK compatible con sbt 2
- SWI-Prolog (`swipl` en PATH)

Java, sbt y swipl deben estar en el PATH de la terminal. Después de instalarlos, abre una terminal nueva.

## Instalación (solo la primera vez)
Opción A (recomendada): doble clic en `INSTALAR_DEPENDENCIAS.bat`.

Opción B (manual, PowerShell desde la raíz del proyecto):
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r python/requirements.txt
cd scala
sbt compile
cd ../web
npm.cmd ci
```

## Ejecutar para presentación
Opción A: doble clic en `INICIAR_PRESENTACION.bat` y abre http://localhost:3000

Opción B (manual):
```powershell
cd web
npm.cmd run dev
```

Luego:
1. Carga uno o varios PDF en la pantalla (o usa los de `data/entrada`).
2. Pulsa **Extraer notas**.
3. Revisa/corrige las materias.
4. Pulsa **Confirmar notas y evaluar**.

La primera evaluación puede tardar mientras sbt descarga/compila dependencias.

## Si falla al confirmar las notas
- Python: instala dependencias con `.\.venv\Scripts\python.exe -m pip install -r python/requirements.txt`. `PYTHON_BIN` permite elegir otro ejecutable.
- Scala: ejecuta `sbt run` dentro de `scala` para ver el diagnóstico. Debe generar `data/entrada/scala_metrics.json`.
- Prolog: confirma `swipl --version`. Si no está en PATH, configura `PROLOG_BIN` en `web/.env.local`.

## Pruebas
```powershell
.\.venv\Scripts\python.exe -m pytest python -q
swipl -q -g "consult('prolog/test_reglas.pl'),consult('prolog/test_recomendador.pl'),(run_tests->halt(0);halt(1))"
cd scala
sbt test
cd ../web
npm.cmd test
npm.cmd run lint
npm.cmd run build
```

## Límites
- PDF con texto seleccionable, hasta 10 MB y 20 páginas por archivo (sin OCR).
- Hasta 20 certificados por carga.
- Al menos 3 materias distintas con notas entre 0 y 20.
- Puntajes orientativos/academicos, no diagnóstico psicológico.
