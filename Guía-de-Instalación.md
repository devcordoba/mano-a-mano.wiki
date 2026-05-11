#  Instrucciones de Instalación

Sigue estos pasos para configurar el entorno de desarrollo local (Frontend Angular + Backend Django).

## 1. Clonar el repositorio
git clone https://github.com/devcordoba/mano-a-mano.git
cd mano-a-mano

## 2. Configurar el Backend (Django)
# (Se recomienda abrir una terminal para este proceso)
cd Backend
python -m venv venv

# Activar entorno virtual:
# En Windows: .\venv\Scripts\activate
# En Linux/Mac: source venv/bin/activate

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# El backend estará en: http://localhost:8000

## 3. Configurar el Frontend (Angular)
# (Abrir una SEGUNDA terminal en la raíz del proyecto)
cd Frontend
npm install
ng serve

# El frontend estará en: http://localhost:4200

---

## 🔍 Endpoints de verificación
- Frontend: http://localhost:4200
- Backend: http://localhost:8000
- API Healthcheck: http://localhost:8000/api/health/
- API Oportunidades: http://localhost:8000/api/oportunidades/

---
## Equipo: PLIGAT Devs | DevCordoba