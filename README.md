# 🌍 Base de Datos de Países

Una base de datos completa con información de todos los países del mundo en formato SQL Server.

## 📋 Contenido

La tabla `paises` incluye:
- **Nombres** en español, inglés y francés
- **Códigos ISO2** (2 letras) e **ISO3** (3 letras)
- **Códigos telefónicos** internacionales

## 🚀 Uso

```sql
-- Ejecuta el script SQL en tu base de datos
USE tu_base_de_datos;
GO

-- Ejecutar Paises.sql
-- El script creará la tabla e insertará los datos automáticamente
```

## 📊 Estructura de la Tabla

| Campo      | Tipo          | Descripción                    |
|------------|---------------|--------------------------------|
| id         | INT           | Identificador único            |
| nombre     | NVARCHAR(150) | Nombre en español              |
| name       | NVARCHAR(150) | Nombre en inglés               |
| nom        | NVARCHAR(150) | Nombre en francés              |
| iso2       | NVARCHAR(2)   | Código ISO de 2 letras (único) |
| iso3       | NVARCHAR(3)   | Código ISO de 3 letras         |
| phone_code | NVARCHAR(20)  | Código telefónico              |

## ✨ Características

- ✅ **Datos completos** de todos los países reconocidos
- ✅ **Multiidioma** (ES, EN, FR)
- ✅ **INSERT seguro** con MERGE (no duplica datos)
- ✅ **Creación automática** de tabla si no existe
- ✅ **Listo para producción**

## 📄 Licencia

Libre uso para proyectos personales y comerciales.

---

⭐ Si te resulta útil, no olvides dejar una estrella!
