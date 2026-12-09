# Catálogo de ejercicios

Dataset propio para una app de entrenamiento. **929 ejercicios** en español, con nombre, equipamiento e indicación técnica.

Gratis: el archivo vive en este repositorio público. No hace falta API key, base de datos ni plan de pago.

## Cómo lo consume la app

Descarga una vez y guárdalo en caché:

```
https://cdn.jsdelivr.net/gh/UnixMatrix/catalogo-ejercicios@main/data/exercises.json
```

Copia directa en GitHub (sin CDN):

```
https://raw.githubusercontent.com/UnixMatrix/catalogo-ejercicios/main/data/exercises.json
```

`data/catalogo.json` es el archivo original, con `prompt` y `status`.  
`data/exercises.json` es el que debe usar la app.

## Forma de cada ejercicio

```json
{
  "uid": "barbellBicepCurl-1",
  "id": "barbellBicepCurl",
  "index": 1,
  "name": "Barbell Bicep Curl",
  "spanish": "Curl de bíceps con barra",
  "equipment": ["Barra"],
  "cue": "De pie, flexiona los codos..."
}
```

Usa `uid` como clave. Hay 3 `id` repetidos (dos ejercicios distintos con el mismo id):

| id | ejercicios |
|---|---|
| `barbellPreacherCurl` | Curl predicador con barra / con barra Z |
| `shotgunRow` | Remo shotgun / remo unilateral en polea |
| `machineLegPressMovingChair` | Prensa con asiento móvil / prensa sentado |

## Nota

El texto es para tu app. No es una base de datos de dominio público de terceros. Una ficha (`Body-Ups`, índice 149) sigue en neerlandés y conviene retraducirla.
