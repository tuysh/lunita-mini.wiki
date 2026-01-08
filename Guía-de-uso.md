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

### Iniciar una Sesión

Una vez que tengas lista tu configuración, es momento de hablar con Lunita usando la clase Sesion. Esta clase se encarga de gestionar el flujo de la charla y mantener la memoria de lo que han platicado.

```python
from lunita import ConfigurarEstrellas, Sesion

# 1. Preparamos los ajustes
configuracion = ConfigurarEstrellas(token="tu_token_aqui", modo="avanzado")

# 2. Iniciamos la sesión
sesion = Sesion(configuracion=configuracion)

# 3. ¡A platicar!
respuesta = sesion.predecir("¿Qué tal tu día, Lunita?")
print(respuesta)
```

#### Métodos y propiedades clave:

* `predecir(entrada: str)`: Es el método principal para enviar mensajes. Envía tu texto a Lunita y espera a que ella responda.
  * **Retorno**: Devuelve un string con la respuesta de Lunita.
  * **Errores**: Si algo sale mal (problemas de conexión o de API), Lunita lanzará un error descriptivo para que sepas qué pasó.

* `historial`: Es una propiedad que te permite asomarte a la memoria de la sesión actual.
  * Devuelve una lista con todos los mensajes intercambiados (tanto los tuyos como los de Lunita) en el formato oficial de mensajes.
  * Útil para guardar la conversación y retomarla después.

Por ejemplo, si quisieras contar el número de mensajes:

```python
print(f"Llevamos {len(sesion.historial)} mensajes intercambiados.")
```