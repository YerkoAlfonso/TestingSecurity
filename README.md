# TestingSecurity

Una guía completa y práctica de pruebas de seguridad para aplicaciones web. Este repositorio contiene documentación detallada, herramientas y procedimientos para realizar análisis de seguridad exhaustivos en tus proyectos.

## 📋 Descripción del Proyecto

TestingSecurity es un repositorio educativo que reúne las mejores prácticas y herramientas para evaluar la seguridad de aplicaciones web. Incluye guías paso a paso para:

- **Análisis de HTTP Headers** - Verificar configuraciones de seguridad en headers HTTP
- **Detección de Inyección SQL** - Identificar y explorar vulnerabilidades de inyección SQL
- **Análisis Estático de Código** - Detectar vulnerabilidades y anti-patterns en el código fuente

## 🗂️ Estructura del Repositorio

```
TestingSecurity/
├── README.md                          # Este archivo
├── HttpHeader                         # Guía de análisis de HTTP headers con shcheck
├── Sql_injection                      # Guía de detección de inyección SQL con sqlmap
├── Analisis de codigo                 # Guía de análisis estático con Semgrep y security-scan
└── shcheck/                           # Herramienta para análisis de HTTP headers
    ├── shcheck.py                     # Script principal
    ├── setup.py                       # Configuración de instalación
    ├── Dockerfile                     # Contenedor Docker
    ├── README.md                      # Documentación de shcheck
    └── tests/                         # Suite de pruebas
```

## 🔐 Guías Incluidas

### 1. 📌 HttpHeader
**Análisis de HTTP Headers de Seguridad**

Guía completa para analizar los headers HTTP de un sitio web usando `shcheck`. Verifica la presencia y configuración correcta de headers de seguridad como:
- Content-Security-Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security (HSTS)
- Y muchos más...

**Archivo:** `HttpHeader`

**Herramienta:** shcheck

**Requisitos:**
- Python 3
- pip3

**Inicio rápido:**
```bash
pip3 install shcheck
python shcheck.py "https://www.ejemplo.com"
```

---

### 2. 🔍 Sql_injection
**Detección de Vulnerabilidades de Inyección SQL**

Guía detallada para identificar y explorar vulnerabilidades de inyección SQL en aplicaciones web usando `sqlmap`. Incluye:
- Instrucciones para obtener cookies de sesión
- Análisis de parámetros POST/GET
- Identificación del tipo de inyección SQL
- Extracción de información de la base de datos
- Interpretación de resultados

**Archivo:** `Sql_injection`

**Herramienta:** sqlmap

**Requisitos:**
- Python 3
- pip3

**Inicio rápido:**
```bash
pip3 install sqlmap
sqlmap -u "http://localhost:5000/endpoint" --data="param=value" -p param --cookie="SESSION_ID=xyz"
```

---

### 3. 🔬 Analisis de codigo
**Análisis Estático de Código de Seguridad**

Guía completa con dos herramientas diferentes:

#### Opción 1: Semgrep
- Análisis multi-lenguaje (Python, JavaScript, Java, C#, Go, etc.)
- Detección de patrones inseguros y vulnerabilidades
- Configuración automática
- Exportación a JSON

**Requisitos:**
- Docker

**Inicio rápido:**
```bash
docker run --rm -v "${PWD}:/src" -w /src semgrep/semgrep semgrep scan --config=auto
```

#### Opción 2: Microsoft Security-Scan
- Análisis optimizado para proyectos .NET/C#
- Detección de vulnerabilidades específicas de la plataforma
- Exportación a formato SARIF
- Integración con Visual Studio

**Requisitos:**
- .NET SDK
- security-scan tool

**Inicio rápido:**
```bash
security-scan "proyecto.sln" --export "resultados.sarif" --verbose
```

**Archivo:** `Analisis de codigo`

---

## 🚀 Inicio Rápido

### Requisitos Previos
- Python 3.7 o superior
- Docker (para Semgrep)
- Git

### Pasos Básicos

1. **Clonar el repositorio:**
```bash
git clone https://github.com/YerkoAlfonsoLopez/TestingSecurity.git
cd TestingSecurity
```

2. **Seleccionar una guía:**
   - Para analizar HTTP Headers: Consulta `HttpHeader`
   - Para detectar Inyección SQL: Consulta `Sql_injection`
   - Para análisis estático de código: Consulta `Analisis de codigo`

3. **Seguir los pasos detallados en cada guía**

## 📚 Documentación Detallada

Cada archivo de guía contiene:

- **Introducción** - Qué es la herramienta y para qué sirve
- **Requisitos** - Todo lo necesario antes de empezar
- **Instalación** - Pasos de instalación paso a paso
- **Uso** - Cómo ejecutar la herramienta
- **Interpretación de Resultados** - Cómo entender los resultados
- **Ejemplos Prácticos** - Casos de uso reales
- **Comandos Adicionales** - Opciones avanzadas

## 🛠️ Herramientas Incluidas

### shcheck
Herramienta para verificar configuración de HTTP headers en sitios web.
- **Ubicación:** `shcheck/`
- **Lenguaje:** Python
- **Licencia:** Ver `shcheck/LICENSE.txt`

## 🎯 Casos de Uso

Este repositorio es ideal para:

- 🎓 **Estudiantes** - Aprender sobre pruebas de seguridad web
- 👨‍💼 **Desarrolladores** - Mejorar la seguridad de sus aplicaciones
- 🔐 **Profesionales de Seguridad** - Evaluar y auditar aplicaciones web
- 🏢 **Equipos de QA** - Implementar pruebas de seguridad en el flujo CI/CD

## ⚠️ Responsabilidad Legal

Las herramientas y técnicas documentadas en este repositorio solo deben usarse:
- ✅ En sistemas que poseas o tengas permiso explícito para auditar
- ✅ Con propósitos educativos y de mejora de seguridad
- ❌ NUNCA para acceso no autorizado a sistemas de terceros
- ❌ NUNCA con intención maliciosa

**El uso no autorizado de estas herramientas puede ser ilegal.**

## 📖 Flujo de Trabajo Recomendado

```
1. Analizar HTTP Headers
   └─> Verificar configuración de seguridad
       └─> Implementar headers faltantes

2. Pruebas de Inyección SQL
   └─> Identificar parámetros vulnerables
       └─> Confirmar vulnerabilidades
           └─> Reportar y parchear

3. Análisis Estático de Código
   └─> Escanear código fuente
       └─> Revisar vulnerabilidades
           └─> Implementar fixes
               └─> Re-escanear para verificar
```

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo licencia MIT. Ver detalles en los archivos individuales.

## 📧 Contacto

**Autor:** Yerko Alfonso López

**GitHub:** [@YerkoAlfonsoLopez](https://github.com/YerkoAlfonsoLopez)

## 🔗 Enlaces Útiles

- [Documentación de shcheck](https://github.com/nbosnac/shcheck)
- [Documentación de sqlmap](http://sqlmap.org/)
- [Documentación de Semgrep](https://semgrep.dev/)
- [Documentación de Microsoft Security Code Scan](https://github.com/microsoft/security-code-scan)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

## 📊 Estado del Proyecto

- ✅ Guías de HTTP Headers
- ✅ Guías de Inyección SQL
- ✅ Guías de Análisis de Código
- 🚧 Ejemplos interactivos (en desarrollo)
- 🚧 Laboratorios prácticos (en desarrollo)

---

**Última actualización:** Mayo 2026

**Versión:** 1.0.0

Creado con ❤️ para mejorar la seguridad de aplicaciones web.
