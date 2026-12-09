# Portafolio de Proyectos IA & Cloud 🚀

¡Hola! Soy **Raúl Delfín Gallardo** Profesional de HR / HCM and People Management en transición hacía la IA Generativa. Aquí presento mis primeras soluciones de **Inteligencia Artificial Generativa (RAG y Agentes)** desplegadas en producción 24/7 sobre **Oracle Cloud Infrastructure (OCI)** con **Nginx** y certificados **SSL/TLS**.

---

## 1. NexusHCM — Asistente RAG Bilingüe de RR.HH. 🤖💼

Asistente virtual inteligente (Español/Inglés) diseñado para resolver consultas de empleados analizando políticas internas y manuales corporativos en PDF, centralizando la información en la nube con respuestas citadas y seguras.

* **Arquitectura:** Pipeline ETL con PyMuPDF + OCI Object Storage + Embeddings (`cohere.embed-v4.0`) + Índice vectorial FAISS + Orquestación LangChain con `cohere.command-a-03-2025`.
* **Características clave:** Cambio de idioma en tiempo real, botones de preguntas frecuentes y sincronización bajo demanda con OCI Bucket.
* **Stack:** `Python` · `OCI GenAI` · `OCI Object Storage` · `LangChain` · `FAISS` · `Streamlit` · `Nginx`

[🌐 Probar NexusHCM en Vivo](https://nexushcm.144.22.231.88.nip.io){ .md-button .md-button--primary }

---

## 2. Triaje E-Commerce BimBam Buy 🛍️

Agente inteligente de **Service Desk y Triaje Automatizado** que evalúa automáticamente la intención, urgencia y sentimiento de las consultas de clientes y afiliados para resolver dudas o escalar tickets.

* **Arquitectura:** Grafo condicional con **LangGraph** (`triaje` -> `auto_resolver` / `pedir_info` / `abrir_ticket`) + Salida estructurada con Pydantic + Motor RAG persistente en FAISS.
* **Características clave:** Clasificación automática de sentimiento y urgencia, métricas en tiempo real y citaciones desplegables de políticas de envío, garantías y devoluciones.
* **Stack:** `Python` · `LangGraph` · `Gemini 2.5 Flash` · `FAISS` · `Pydantic` · `Streamlit` · `OCI Compute`

[🌐 Probar BimBam Buy en Vivo](https://bimbambuy.144-22-231-88.nip.io/){ .md-button .md-button--primary }

---

## 3. ElectroGuía AI — Asistente Técnico Eléctrico ⚡

Asistente técnico especializado para electricistas e instaladores en Argentina. Combina normativa eléctrica oficial con búsqueda web en tiempo real mediante un enfoque de **RAG Adaptativo**.

* **Arquitectura:** Motor híbrido con juez de relevancia que consulta manuales normativos (**AEA 90364**, **IRAM**, **Ley de Ohm**) en FAISS y activa **Tavily Search** automáticamente cuando se requieren precios o datos actuales de mercado.
* **Características clave:** Trazabilidad exacta por documento y página, y catálogo interactivo de 16 preguntas frecuentes organizadas en 4 módulos pedagógicos.
* **Stack:** `Python` · `OCI GenAI (Cohere)` · `LangChain` · `Tavily Search API` · `FAISS` · `Streamlit`

[🌐 Probar ElectroGuía AI en Vivo](https://electroguia.144.22.231.88.nip.io){ .md-button .md-button--primary }

---

## 📬 Contacto y Código Fuente

Puedes explorar el código fuente, arquitectura y pruebas automatizadas (`pytest`) de cada proyecto directamente en mi perfil de GitHub:

[Ver perfil en GitHub](https://github.com/rauldelfingallardo-afk/rauldelfingallardo-afk.github.io.git){ .md-button }
