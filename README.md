# PokerVitoria

Aplicación web multijugador de Texas Hold’em, desarrollada como Trabajo de Fin de Grado en Ingeniería Informática. Permite crear partidas privadas o buscar partidas públicas y jugar en tiempo real con fichas virtuales.

## Instalación

Para ejecutar el proyecto en Windows, crea un entorno virtual e instala las dependencias:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

Abre `http://127.0.0.1:8000/` en el navegador.

## Uso

Crea una cuenta, busca una partida pública o comparte el código de una mesa privada. La mesa actualiza los turnos, las cartas y las apuestas en tiempo real.

## Desarrollo y Pruebas

El proyecto utiliza Python, Django, Django Channels y Daphne, con SQLite para desarrollo y PostgreSQL para despliegue. Incluye pruebas de los flujos de partidas y de la evaluación de manos, entre otras.