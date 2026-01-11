# Ayuda Mágica y Solución de Problemas

A veces Lunita se marea o los astros no se alinean. No te preocupes, aquí te explico qué significan sus mensajes de error "místicos" para que puedas arreglarlos en el mundo real.

## Tabla de Traducción

Lunita nunca te dirá "Error 401 Unauthorized", ella te dirá que los duendes no la dejan pasar. Aquí tienes la traducción:

| Qué dice Lunita 🔮 | Qué significa (Técnico) 💻 | Solución 🛠️ |
| :--- | :--- | :--- |
| **"Parece que se te olvidó el token mágico..."** | **Error 401/403**: Token inválido o ausente. | Revisa que tu API Key de Groq esté bien escrita en tu código o archivo `.env`. |
| **"Busqué en mi bola de cristal... pero no encontré nada"** | **Error 404**: Recurso no encontrado. | Es raro ver esto, pero puede que el modelo que intentas usar no exista o haya cambiado de nombre. |
| **"Ese mensaje es más grande que mi amor por la humanidad..."** | **Error 413**: Payload too large. | Tu mensaje es demasiado largo. Intenta enviar textos más cortos. |
| **"Entendí tus palabras, pero mi cabecita se hizo un lío..."** | **Error 422**: Validation Error. | Enviaste parámetros incorrectos en la configuración (ej. temperatura fuera de rango). |
| **"¡Ay, me dio un mareo de tantas visiones!"** | **Error 429**: Rate Limit. | ¡Vas muy rápido! Groq tiene un límite de peticiones por minuto. Espera unos segundos. |
| **"Se me rompió la varita..."** | **Error 500+**: Error del servidor. | Los servidores de Groq tienen problemas. Toca esperar a que los arreglen. |

## ¿Sigue fallando?

Si el problema persiste y no es ninguno de los anteriores:
1. Asegúrate de tener internet.
2. Actualiza la librería: `pip install --upgrade lunita-mini`
3. Abre un [Issue en GitHub](https://github.com/Tuysh/lunita-mini/issues).

---
[🏠 Volver al Inicio](Home)
