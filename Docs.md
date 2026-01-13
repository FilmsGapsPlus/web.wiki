## 📘 **Documentación API – AnusDBs**

API REST para obtener información de películas, series, canales **y descargar videos** de redes sociales en formato JSON.

**URL base**  
```
https://anusdbs.onrender.com/
```

---

### 🔑 Autenticación

Actualmente **solo los endpoints de películas, series y canales requieren API Key**.  
El endpoint de descarga **NO necesita apikey** (por el momento).

| Parámetro   | Tipo   | Obligatorio | Ejemplo                              |
|-------------|--------|-------------|--------------------------------------|
| apikey      | query  | Sí*         | `?apikey=f3b8c9e24a6d4f5b9e1c7a2d8b0f4c91` |

> [!IMPORTANT]  
> *Obligatorio **solo** para: `/api/movies`, `/api/series`, `/api/channels`  
> Sin API Key válida → **403 Forbidden**

---

### 📂 Recursos disponibles

| Recurso                             | Descripción                                | Método | Requiere API Key? |
|-------------------------------------|--------------------------------------------|--------|-------------------|
| `/api/movies`                       | Listado y búsqueda de películas            | GET    | Sí                |
| `/api/series`                       | Listado y búsqueda de series               | GET    | Sí                |
| `/api/channels`                     | Países disponibles (códigos ISO)           | GET    | Sí                |
| `/api/channels/iso/{iso}`           | Canales de un país específico              | GET    | Sí                |
| `/v2/api/download/tt?url=`          | Descargar video de **TikTok**              | GET    | No                |
| `/v2/api/download/ig?url=`          | Descargar video de **Instagram**           | GET    | No                |
| `/v2/api/download/yt?url=`          | Descargar video de **YouTube**             | GET    | No                |

> [!NOTE]  
> Cualquier otra ruta devuelve **404 Not Found**.

---

### 🎬 Listado de películas

`GET /api/movies`

Ejemplo:  
```
https://anusdbs.onrender.com/api/movies?apikey={APIKEY}
```

---

### 📺 Listado de series

`GET /api/series`

Ejemplo:  
```
https://anusdbs.onrender.com/api/series?apikey={APIKEY}
```

---

### 🌍 Países con canales disponibles

Devuelve códigos ISO de países con canales.

`GET /api/channels`

Ejemplo:  
```
https://anusdbs.onrender.com/api/channels?apikey={APIKEY}
```

---

### 📡 Canales por país

`GET /api/channels/iso/{iso}`

Ejemplos:  
```
https://anusdbs.onrender.com/api/channels/iso/us?apikey={APIKEY}
```  
```
https://anusdbs.onrender.com/api/channels/iso/do?apikey={APIKEY}
```

---

### 📥 Descargador de videos sociales (v2)

**Endpoints disponibles:**

`GET /v2/api/download/tt?url={URL_TIKTOK}`

`GET /v2/api/download/ig?url={URL_INSTAGRAM}`

`GET /v2/api/download/yt?url={URL_YOUTUBE}`

**Parámetros opcionales** (query string)

| Parámetro | Tipo    | Por defecto | Descripción                                      |
|-----------|---------|-------------|--------------------------------------------------|
| cache     | boolean | true        | `true` → usa caché si existe / `false` → fuerza descarga nueva |

**Ejemplos reales:**

```
https://anusdbs.onrender.com/v2/api/download/tt?url=https://www.tiktok.com/@usuario/video/123456789
```
```
https://anusdbs.onrender.com/v2/api/download/ig?url=https://www.instagram.com/reel/CzAbCdEfGhI
```
```
[https://anusdbs.onrender.com/v2/api/download/yt?urlhttps://youtu.be/dQw4w9WgXcQ?cache=false](https://anusdbs.onrender.com/v2/api/download/yt?url=https://youtu.be/dQw4w9WgXcQ?cache=false)
```

> [!TIP]  
> Usa `cache=false` cuando necesites la versión más reciente del video.

---

### 📊 Control de cantidad de resultados (solo movies/series/channels)

| Parámetro | Descripción              | Valor por defecto | Máximo | Obligatorio |
|-----------|--------------------------|-------------------|--------|-------------|
| limit     | Cantidad de resultados   | 50                | 999    | No          |

Ejemplo:  
```
...?apikey={APIKEY}&limit=150
```

> [!WARNING]  
> Valores > 999 serán rechazados.

---

### 🔍 Búsqueda de contenido (movies y series)

Usa el parámetro `search` en formato `clave=valor`

| Tipo de búsqueda         | Formato               | Ejemplo                       |
|--------------------------|-----------------------|-------------------------------|
| Por título               | search=titulo=NOMBRE  | search=titulo=interstellar    |
| Por género/categoría     | search=generos=VALOR  | search=generos=accion         |

Ejemplo completo:  
```
https://anusdbs.onrender.com/api/movies?apikey={APIKEY}&search=titulo=interstellar&limit=20
```

> [!TIP]  
> La búsqueda por defecto solo revisa los primeros 50 resultados. Usa `limit` para ampliar.

---

### 🎯 Detalle de un elemento (por ID)

| Recurso               | Descripción                     | Ejemplo de URL                                                                 |
|-----------------------|---------------------------------|--------------------------------------------------------------------------------|
| `/api/movies/{id}`    | Detalle completo de película    | /api/movies/0014ab42532b2bd0a87f6a601a3c3668?apikey={APIKEY}                 |
| `/api/series/{id}`    | Detalle completo de serie       | /api/series/algun-id-aqui?apikey={APIKEY}                               |

> [!IMPORTANT]  
> El ID es **obligatorio** y debe ser **exacto** (normalmente hash de 32 caracteres).

---

### 🧾 Estructura general de las respuestas

Todas las respuestas (excepto algunas descargas) siguen este formato:

```
{
  "success": true,
  "status": 200,
  "count": 8,
  "cached": true,
  "data": [
    // ... elementos reales aquí
  ]
}
```

| Campo     | Tipo    | Descripción                              |
|-----------|---------|------------------------------------------|
| success   | boolean | ¿La petición fue exitosa?                |
| status    | number  | Código HTTP de la respuesta              |
| count     | number  | Cantidad de elementos en `data`          |
| cached    | boolean | ¿Vino desde caché?                       |
| data      | array   | Contenido principal (lo que realmente importa) |

> [!TIP]  
> La información valiosa siempre está dentro de **`data`**.