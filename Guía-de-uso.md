# Guía de uso

¡Qué alegría! Te animaste a usar a Lunita a pesar de fallar el 99% de las veces ¡Lunita estaría muy feliz!

## Requisitos

Antes de empezar con el uso de Lunita debemos ver los requisitos

* Tener `Python 3.10` como mínimo instalado
* Tener `pip`
* Tener una cuenta en `groq`

## Instalación

¡Lunita se encuentra en pypi!

```bash
pip install lunita-mini
```

## Uso básico

Para empezar a usar Lunita debemos conocer un poco sobre las partes que podemos utilizar y cómo debemos utilizarlas

### Configuración

El componente más importante es `ConfigurarEstrellas`

¡La parte más relevante ha llegado y es el uso práctico!

```python
from lunita import ConfigurarEstrellas

configuracion = ConfigurarEstrellas(token="token")
```

Los parámetros de esta clase son los siguientes:
* **token**: Este es el único parámetro obligatorio para usar a Lunita y si es el token de `groq`
* **modo**: (opcional) Sirve para configurar que modelo utilizar `gpt-oss-20b` o `gpt-oss-120b`
* **historial**: (opcional) ¡Si tuviste una conversación con Lunita anterior puedes cargarla aquí!
* **instrucciones adicionales**: ¿Quieres que Lunita sea además cocinera? Aquí le puedes especificar instrucciones adicionales
