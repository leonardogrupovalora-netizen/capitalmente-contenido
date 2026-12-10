# Capitalmente — contenido

Fuente de datos que el sitio https://capitalmente.com.mx descarga solo, con el plugin
**Capitalmente Sync**, para publicar las notas nuevas sin intervención manual.

- `content.json` — todas las notas, secciones e indicadores. El campo `version` es lo que el
  plugin compara para saber si hay algo nuevo.
- `img/` — las fotos de las notas, en JPG, nombradas con la clave `image` de cada nota.

URL que se configura en el plugin (Ajustes → Capitalmente Sync):

```
https://raw.githubusercontent.com/leonardogrupovalora-netizen/capitalmente-contenido/main/
```

Este repositorio lo actualiza una tarea programada cada 2 horas. No se edita a mano.
