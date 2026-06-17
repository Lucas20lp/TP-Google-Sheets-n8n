Trabajo Práctico - Integración Google Sheets y n8n
Alumno

Pulido Lucas Daniel

Objetivo

El objetivo de este trabajo práctico fue realizar la integración entre Google Sheets y n8n utilizando una cuenta de servicio de Google Cloud.

La automatización permite que n8n pueda leer información existente desde una hoja de cálculo e insertar nuevos registros automáticamente.

Documentación completa

La documentación detallada del proceso realizado se encuentra en el siguiente Google Docs:

📄 Documentación del proceso:
https://docs.google.com/document/d/1WQXHKbrh-J-S1UPJiTO0TaZV-gpW3g4oHnLscpnUy4E/edit?usp=sharing

Tecnologías utilizadas
Google Cloud Console
Google Sheets API
Google Drive API
Google Sheets
n8n
Cuenta de servicio de Google Cloud
Proceso realizado
1. Creación del proyecto en Google Cloud

Se creó un proyecto en Google Cloud Console para administrar los servicios necesarios para la integración.

2. Activación de APIs

Se habilitaron las siguientes APIs:

Google Sheets API
Google Drive API

Estas permiten la comunicación entre n8n y Google Sheets.

3. Creación de cuenta de servicio

Se creó una cuenta de servicio en Google Cloud para permitir la autenticación segura desde n8n.

Luego se generaron las credenciales en formato JSON.

4. Configuración de Google Sheets

Se creó una hoja de cálculo con las siguientes columnas:

Nombre
Email
Ciudad

La hoja fue compartida con el correo perteneciente a la cuenta de servicio para permitir el acceso desde n8n.

5. Configuración en n8n

Se creó una credencial utilizando:

Service Account Email
Private Key

La conexión fue validada correctamente.

Flujo creado en n8n

El flujo permite realizar dos operaciones principales:

Lectura de datos

Se utilizó el nodo:

Get Rows in Sheet

Este nodo permite obtener los registros almacenados en Google Sheets.

Inserción de datos

Se utilizó el nodo:

Append Row in Sheet

Este nodo permite agregar nuevos registros automáticamente a la hoja.

Evidencias
Google Sheets

Captura de la hoja con datos de prueba:




Flujo n8n

Captura del flujo configurado:




Exportación del flujo n8n

El flujo utilizado fue exportado en formato JSON.

Archivo:

google-sheets-n8n-workflow.json

Estructura del proyecto
Proyecto-GoogleSheets-n8n
│
├── README.md
│
├── google-sheets-n8n-workflow.json
│
└── capturas
    ├── google-sheet.png
    └── n8n-workflow.png
Resultado final

La integración entre Google Sheets y n8n fue realizada correctamente.

El flujo permite leer información existente e insertar nuevos registros automáticamente utilizando una cuenta de servicio de Google Cloud.
