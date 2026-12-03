# Cotiza — Gestión de cotizaciones

Aplicación sencilla para crear y organizar cotizaciones desde el navegador.

## Uso

Abre `index.html` en un navegador moderno o sirve esta carpeta con un servidor estático, por ejemplo:

```sh
python3 -m http.server 8000
```

La aplicación permite crear, editar y eliminar cotizaciones; añadir conceptos con cantidad y precio unitario; calcular subtotal, IVA y total; y buscar o filtrar por estado. Los datos se guardan en el almacenamiento local del navegador y permanecen en ese navegador en el mismo dispositivo.

No se necesita instalar dependencias ni configurar un servidor de aplicación.