**Idioma:** **Español** · [English](README.en.md)

# ⛴️ Click & Collect a bordo · Fred. Olsen Express

Prototipo para pedir en la cafetería del barco desde el móvil y recoger sin hacer cola. Creado en el **Hackathon de Talento Canario**.

**[Probar la app del pasajero](https://mosaico-hackathon-talento-canario.github.io/click-and-collect-fred-olsen/cliente/)** · **[Vista de demostración en PC](https://mosaico-hackathon-talento-canario.github.io/click-and-collect-fred-olsen/cliente_pc/)** · **[Panel de tripulación](https://mosaico-hackathon-talento-canario.github.io/click-and-collect-fred-olsen/admin/)**

![App del pasajero](docs/pasajero.png)

![Panel de tripulación](docs/tripulacion.png)

## Funcionalidades

- Catálogo con ofertas, carrito, elección de cafetería (proa, centro o popa) y pago simulado.
- Tiempo de espera estimado según la cola de cada cafetería.
- Panel de tripulación con pedidos en preparación, listos y control de stock.
- Sincronización en tiempo real con Firebase Firestore.
- Interfaz en varios idiomas.

## Tecnologías

React 18 · Tailwind CSS · Firebase Firestore · GitHub Pages. Sin paso de compilación: los módulos se cargan desde CDN.

## Ejecutar en local

```bash
python -m http.server 8000
```

Abre <http://localhost:8000>.

## Estructura

| Ruta | Contenido |
|---|---|
| `src/App.jsx` | Aplicación (pasajero y tripulación) |
| `cliente/`, `cliente_pc/`, `admin/` | Puntos de entrada |
| `data/` | Catálogo de la cafetería |
| `assets/` | Logotipos |

## Equipo

Alejandro Delgado · Javier Ruano

> Es un prototipo de hackathon, no un producto oficial de Fred. Olsen Express. Los pagos son simulados.
