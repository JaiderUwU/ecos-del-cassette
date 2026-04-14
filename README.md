# 📼 Ecos de un Cassette (The Frequency Archive)

> Una instalación de arte digital interactiva que transforma sentimientos anónimos en experiencias sonoras y visuales únicas utilizando Inteligencia Artificial.

![Estado](https://img.shields.io/badge/Estado-En_Desarrollo-orange)
![Arquitectura](https://img.shields.io/badge/Arquitectura-Microservicios-blue)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green)

## 📖 Sobre el Proyecto

"Ecos de un Cassette" funciona como un buzón melancólico digital. Los usuarios depositan una frase o dedicatoria, y el sistema analiza la carga emocional del mensaje para generar una estética visual (colores cinematográficos) y recomendar una canción ad-hoc. 

Este proyecto nace como una exploración técnica integral que abarca el diseño de interfaces emocionales (UX/UI), la arquitectura de microservicios y el despliegue multi-nube.

## 🏗️ Arquitectura Técnica

El proyecto funciona bajo una arquitectura de microservicios que separa la lógica principal de los modelos de inteligencia artificial:

* **Frontend:** Interfaz interactiva y minimalista simulando un cassette antiguo (HTML, CSS Cinematográfico, JavaScript).
* **Microservicio IA:** Servidor en **Python (Flask)** integrado con *Google Cloud Natural Language API* para el análisis de sentimientos y asignación de espectros de color.
* **Backend Core (En progreso):** Servidor principal construido en **Java (Spring Boot)**. Gestionará el flujo de peticiones y la comunicación con APIs externas.
* **Base de Datos (En progreso):** **MongoDB** para el almacenamiento permanente de las memorias como documentos NoSQL.
* **Infraestructura:** Despliegue planificado en máquinas virtuales de **Google Cloud Platform (Compute Engine)**.

## ✨ Características Principales

- [x] Interfaz de usuario interactiva (Cassette animado con CSS puro).
- [x] Análisis de sentimientos en tiempo real mediante IA (Procesamiento de Lenguaje Natural).
- [x] Clasificación de emociones en 5 espectros (Tristeza, Nostalgia, Quietud, Ternura, Euforia) con asignación de paleta de colores.
- [ ] Conexión a Base de Datos NoSQL (MongoDB) para persistencia de datos.
- [ ] Integración con API de Spotify para recomendaciones musicales automatizadas.
- [ ] Despliegue en la nube (GCP).

## 🚀 Cómo ejecutarlo localmente (Modo Desarrollo)

*Nota: Actualmente el proyecto consta del Frontend y el Microservicio de Inteligencia Artificial en Python.*

### Requisitos previos
* Python 3.12+
* Java JDK 17 o superior (Próximamente)
* Cuenta de Google Cloud con API de Natural Language habilitada.

### Pasos de Instalación

1. **Clona este repositorio:**
   ```bash
   git clone [https://github.com/TU-USUARIO/ecos-cassette.git](https://github.com/TU-USUARIO/ecos-cassette.git)
