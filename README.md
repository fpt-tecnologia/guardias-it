# Guardias IT

Rol de guardias del equipo de Infraestructura y Servicios TI de Planet Fitness México
(Fitness Para Todos): quién cubre la guardia de 18:00 a 23:00 cada día, quién está en oficina,
vacaciones y días festivos.

Es una sola página estática (`index.html`) con los datos incluidos. No usa servidor, base de
datos ni dependencias; solo carga tipografías de Google Fonts.

Responsable: Jesús Garduño Montiel, Infraestructura y Servicios TI.

---

## Antes de publicar

**GitHub Pages publica en internet abierto.** Cualquiera con la liga ve la página, aunque el
repositorio sea privado. `index.html` lleva los nombres de pila del equipo de IT, sus días de
guardia y sus periodos de vacaciones.

- Publícalo dentro de la organización de FPT en GitHub, no en una cuenta personal.
- La página incluye `<meta name="robots" content="noindex,nofollow">`, así que los buscadores
  no deberían indexarla. Eso no la hace privada: quien tenga la liga entra.
- No agregues apellidos, teléfonos ni correos a la página sin volver a valorar esto.

## Cómo se genera

La página **no se edita a mano**. Sale de `Calendario guardias IT.xlsx`, que es la fuente
única, más el catálogo `festivos.md`. Todo el procedimiento está en
`OneDrive\Claude\guardias\LEEME.md`.

```
python generar.py
```

Eso reescribe `index.html` en esta carpeta. Después:

```
git add index.html
git commit -m "Actualiza el rol"
git push
```

GitHub Pages republica solo en un par de minutos.

## Qué muestra

- El día enfocado: guardia de 18:00 a 23:00, quién está en oficina y avisos de festivo o
  vacaciones. Al abrir, el día enfocado es hoy.
- Los 7 días siguientes, en una tira que se puede recorrer.
- El calendario del mes, con el color de cada persona.
- Filtro por persona, que resalta sus días y dice cuándo le toca la siguiente guardia.
- Reparto de guardias del mes y lista de vacaciones y festivos.

Funciona en celular y se adapta al tema claro u oscuro del dispositivo.
