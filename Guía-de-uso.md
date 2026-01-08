# Guía de Uso

¡Qué alegría! Gracias por animarte a usar a **Lunita** (aunque a veces sea un poco impredecible, ¡ella está muy feliz de ayudarte!). Sigue estos pasos para ponerla en marcha rápidamente.

## Requisitos previos

Antes de comenzar, asegúrate de contar con lo siguiente:

* **Python 3.10** o superior.
* Gestor de paquetes **pip**.
* Una cuenta y API Key en [Groq](https://groq.com/).

## Instalación

Lunita está disponible en PyPI, por lo que puedes instalarla fácilmente con el siguiente comando:

```bash
pip install lunita-mini

```

## Uso básico

Para interactuar con Lunita, es fundamental entender cómo configurar sus componentes principales.

### Configuración inicial

El corazón de la librería es la clase `ConfigurarEstrellas`. Aquí es donde defines las credenciales y el comportamiento de Lunita.

```python
from lunita import ConfigurarEstrellas

# Inicialización básica
configuracion = ConfigurarEstrellas(token="tu_token_de_groq")

```

#### Parámetros disponibles:

* **`token`** (Obligatorio): Tu API Key de Groq.
* **`modo`** (Opcional): Define qué modelo utilizar. Opciones: `normal` o `avanzado`.
* **`historial`** (Opcional): Permite cargar una conversación previa para mantener el contexto.
* **`instrucciones_adicionales`** (Opcional): ¿Quieres que Lunita sea una experta cocinera o una asistente formal? Aquí puedes añadirle reglas extra o forma de actuar.

### 