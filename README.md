# popusintes-rack

Popusintes es una línea de sintetizadores creada por piruetas.

Este repositorio aloja versiones en Eurorack virtual para ser usadas en el software VCV Rack.

## Criterios de diseño e inspiraciones

- Los módulos están inspirados en filosofía, teoría y práctica de la síntesis sonora modular.
- Están en español con lenguaje no militar.
- Las simetrías y las sincronizaciones son evitadas.
- Hay luces.

## Módulos

### atenu

Atenuadora pasiva doble. Versión virtual de [atenu](https://github.com/piruetasxyz/atenu).

- Tiene 2 canales independientes y monofónicos, a y b. Cada uno tiene una entrada, una perilla y una salida.
- La perilla va de 0% (silencio) a 100% (la misma señal, valor por defecto). No amplifica ni invierte.
- Sin cable en la entrada, la salida queda en 0V.
- Con el módulo desactivado (bypass), cada entrada pasa a su salida sin atenuar.

### compa

Comparadores

### envo

Generador de envolventes.

### pane

Panel en blanco.

### recta

Osciladores de ondas rectangulares

### relo

Relojes

### rerelo

Más relojes

### secu

Secuenciadores

### suma

Mezcladora de 3 entradas. Versión virtual de [suma](https://github.com/piruetasxyz/suma).

- Tiene 3 entradas monofónicas, cada una con su perilla de volumen, y 1 salida con la suma de las 3, sin invertir.
- Cada perilla va de 0% (silencio) a 100% (la misma señal, valor por defecto).
- La salida recorta en ±10V.
- La curva de las perillas se elige con click derecho, en el menú "curva de las perillas", y se guarda en el patch:
  - `exp (A100k)`: logarítmica, como los potenciómetros de la placa (valor por defecto).
  - `lin (B100k)`: lineal, como potenciómetros B100k.
- Con el módulo desactivado (bypass), la entrada 1 pasa a la salida sin cambios.

## Estructura del repositorio

- [res/](./res/)
- [src/](./src/)
- [.gitignore](./.gitignore)
- [LICENSE](./LICENSE)
- [Makefile](./Makefile)
- [plugin.json](./plugin.json)
- [README.md](./README.md): este archivo.

## Desarrollo

Módulos programados en C++, usando el editor de texto Visual Studio Code.

## Compilar

```bash
make dep && make && make dist
```

## Gráficas

Las gráficas están hechas con el software Inkscape, y en formato SVG.

Los textos usan la tipografía Talagante de Uno Cá.

## Bibliografía

- <https://vcvrack.com/manual/PluginDevelopmentTutorial>
- <https://vcvrack.com/manual/Building>
- <https://github.com/VCVRack/library#vcv-library-database>
- <https://vcvrack.com/manual/Manifest>
