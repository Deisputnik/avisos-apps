# Avisos de las apps de Neogest Lab

Reloj gratuito que llama a las funciones de avisos de las apps:

- `medicator.yml`: Pastillero al Día (antes MEDICATOR), cada 5 minutos.
- `ghplus.yml`: Casa al Día (antes GH PLUS), cuatro veces por hora (la app solo envía un resumen al día, entre las 08:00 y las 08:59, hora de Madrid).

No hay claves guardadas: GitHub firma un token temporal (OIDC) y cada app acepta únicamente su flujo, en la rama `main` de este repositorio. No cambies el nombre del repositorio, de la rama ni de los archivos.

GitHub puede retrasar las ejecuciones y desactiva los flujos programados tras 60 días sin actividad en el repositorio.

By Neogest Lab

## Latido

`latido.yml` deja una marca de fecha los días 1 y 15 de cada mes. Sin actividad durante 60 días, GitHub desactiva los flujos programados de un repositorio público y los avisos dejarían de salir.
