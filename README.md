# Asistiface

Sistema de reconocimiento facial offline para el control de asistencia en restaurantes escolares.

## Descripción

Asistiface es un sistema tecnológico desarrollado para registrar automáticamente la asistencia de estudiantes al restaurante escolar mediante reconocimiento facial, utilizando un entorno completamente offline.

El sistema permite que las instituciones educativas puedan controlar el ingreso de estudiantes sin necesidad de conexión a internet, reduciendo errores humanos y optimizando el proceso de registro.

## Objetivo del proyecto

Desarrollar un sistema de reconocimiento facial accesible, económico y funcional que permita automatizar el registro de asistencia de estudiantes en el restaurante escolar mediante tecnologías de software libre y hardware de bajo costo.

## Problemática

En muchas instituciones educativas el control de asistencia al restaurante escolar se realiza de manera manual, lo que genera:

* Pérdida de tiempo
* Errores en el registro
* Dificultad para llevar control diario
* Riesgo de suplantación
* Falta de digitalización
* Dependencia de internet en algunos sistemas

Asistiface busca solucionar estos problemas mediante un sistema autónomo y offline.

## Funcionamiento

1. El estudiante se ubica frente al sistema
2. Presiona el botón de captura
3. La ESP32-CAM toma la imagen
4. La imagen se envía por red local (AP)
5. Python procesa el rostro
6. Se compara con la base de datos
7. Se identifica al estudiante
8. Se registra la asistencia en Excel
9. El sistema verifica si hay una USB
10. Se genera una copia de seguridad automáticamente

## Características principales

* Funcionamiento offline
* Reconocimiento facial automático
* Base de datos local
* Copia automática en USB
* Interfaz sencilla para estudiantes
* Inicio automático del sistema en Ubuntu
* No requiere configuración por parte de los profesores
* Sistema autónomo
* Bajo costo de implementación

## Tecnologías utilizadas

* Python
* OpenCV
* Haar Cascade
* ESP32-CAM
* Ubuntu
* HTTP
* Red local AP
* Excel
* Interfaz gráfica
* Hardware embebido

## Arquitectura del sistema

ESP32-CAM → Red AP → Computador Ubuntu → Python → Base de datos → Excel → USB

## Estructura del proyecto

```
Asistiface/
│
├── index.html
├── manual.html
├── contacto.html
├── estilos.css
│
├── sistema/
│   ├── reconocimiento.py
│   ├── captura.py
│   ├── base_datos/
│   ├── estudiantes/
│   └── listas_excel/
│
├── imagenes/
│
└── README.md
```

## Instalación

1. Instalar Ubuntu en el computador servidor
2. Conectar ESP32-CAM
3. Configurar red AP
4. Instalar Python y dependencias
5. Ejecutar el sistema
6. Configurar inicio automático

## Uso

1. Encender el computador
2. El sistema inicia automáticamente
3. El estudiante presiona el botón
4. Se realiza el reconocimiento
5. Se registra la asistencia

## Ventajas

* No necesita internet
* Fácil de usar
* Económico
* Seguro
* Escalable
* Automatizado
* Portable
* Software libre

## Aplicaciones

* Restaurantes escolares
* Control de asistencia
* Empresas
* Acceso a instalaciones
* Control de personal
* Instituciones educativas

## Estado del proyecto

En desarrollo y pruebas en institución educativa.

## Autor

Jesús Ramos
Proyecto tecnológico 2026

## Licencia

Uso educativo y académico.
