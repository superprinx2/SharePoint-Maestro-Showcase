# SharePoint Maestro

> Vitrina pública del proyecto. El código fuente es privado (uso corporativo).

Aplicación de escritorio para administrar el almacenamiento de SharePoint Online: mide el espacio real de cada sitio y carpeta (archivos + historial de versiones + papelera), encuentra qué ocupa la cuota y gestiona las papeleras de todo el tenant.

## Logro

Desarrollada para resolver un incidente real de cuota excedida en SharePoint Online, donde las herramientas nativas solo mostraban totales con horas de retraso. Permitió liberar varios terabytes **sin perder información**: todo se copió y verificó en disco antes de eliminar.

## Funciones

- Explorador sitios › bibliotecas › carpetas ordenado por tamaño real
- Papeleras globales y por sitio, con lectura paginada (evita el umbral de 5,000 elementos)
- Ranking de sitios y meta de liberación para volver a la cuota
- Bitácora de todo lo eliminado
- Interfaz que nunca se congela (consultas en hilos de fondo, progreso con ETA)
- Parches por módulo verificados con SHA-256

## Stack

Python · tkinter · Microsoft Graph · SharePoint REST/CSOM · PnP.PowerShell · SQLite

---
Autor: **Gabriel Obregón Luciani** — Infraestructura TI · [Linktree](https://linktr.ee/gabluciani)
