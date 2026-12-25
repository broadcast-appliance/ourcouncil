[English](README.md) · **Español**

<h1 align="center">OurCouncil</h1>

<p align="center">
  <strong>Orden del día, bancas, votos e informe, en una sola mesa.</strong><br>
  Para concejos, legislaturas y comisiones que sesionan en público, con integrantes en el recinto o a distancia.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

Una sesión pública tiene reglas, y todas se ven: el quórum, quién tiene la palabra, qué punto se trata, cómo votó
cada uno. OurCouncil tiene el recinto, el orden del día y la transmisión en la misma ventana.

## Qué podés hacer

- **Ver el recinto de un vistazo.** Cada banca con su integrante, quién está presente y quién habla, con el quórum
  ya calculado.
- **Dibujar tu sala.** Hemiciclo, herradura, enfrentadas, filas o mesa, y después arrastrás cada banca a su lugar. La misma
  sala se ve en la mesa, en el tablero de la votación y en la página.
- **Avanzar con el orden del día.** El punto en tratamiento sale en los rótulos de la pantalla y en el informe.
- **Llevar la lista de oradores.** Le das la palabra al que sigue con un clic.
- **Usar los micrófonos Bosch de las bancas.** Si tu sala los tiene, al abrirse uno aparece el nombre y la cámara de
  quien habla. En sesión reservada no muestran a nadie. Por ahora está probado con un equipo simulado.
- **Votar banca por banca.** Nominal, a mano alzada o secreta, con la mayoría que pide cada punto. Dice si
  alcanza antes de proclamar, no deja seguir si falta un voto y registra quién desempató.
- **Hacer una pausa sin sustos.** En el cuarto intermedio sale una placa con la hora de vuelta y se corta el sonido. En
  una sesión reservada, además, se frenan la grabación y la transcripción.
- **Tener escrito lo que se dijo.** Con un botón, lo que se dice queda en un archivo y sale como subtítulos en el vivo.
- **Cuidar a quien visita la sala.** Si viene una escuela, podés tapar las caras del público en la transmisión y dejar a
  la vista a quienes sesionan. No es infalible: puede escaparse alguna.
- **Sumar a los que no están en la sala.** Entran desde el navegador con un enlace.
- **Que cualquiera encuentre qué se decidió.** La página busca por calle, tema o expediente, en esta sesión y en las
  anteriores que publicaste. Muestra cómo votó cada banca y abre el video en ese momento.
- **Terminar con los documentos listos.** El acta en PDF, con asistencia, horas y cómo votó cada uno, y la grabación en tu computadora. Podés transmitir la sesión
  por YouTube.
- **Pedir lo que necesitás con tus palabras.** «Cargá el orden del día de la sesión», «¿Qué mayoría necesita este
  punto?». El asistente incluido contesta y lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

<p align="center">
  <img alt="La página que abre el público en su teléfono o su computadora" src="docs/screenshots/es/page.jpg" width="600">
</p>

## Arrancá con una sesión armada, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Sesión ordinaria** | Bancas, quórum y votación nominal |
| **Reunión de comisión** | Expedientes y dictámenes |
| **Audiencia pública** | Oradores inscriptos, por turno |
| **Acto de gobierno** | Himno, discursos y prensa |

Siete pasos te llevan desde los expedientes hasta el acta: preparar, integrantes, orden del día, acreditar,
sesionar, votar y terminar.

Cuatro temas cambian todo el aspecto con un clic: Recinto, Bandera, Mármol y Nocturna.

<p align="center">
  <img alt="La misma pantalla de inicio con otro tema" src="docs/screenshots/es/themes.jpg" width="860">
</p>

Antes de confiar en la asistencia y el voto a distancia, revisá tu reglamento. El registro oficial es siempre el
que certifica tu secretaría.

## Probalo

> [!NOTE]
> Todavía no hay un instalador para bajar. El primero va a aparecer en **Releases**, en este repositorio.
> Mientras tanto se puede compilar.

Necesitás Windows 10 (1809) o posterior de 64 bits, o una Mac con Apple Silicon y macOS 13.3 o posterior.
Con los dos repositorios uno al lado del otro:

```bash
git clone https://github.com/broadcast-appliance/ourcouncil.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourcouncil/BASE)"
make deps
make app VERSION_ARCHIVO=../ourcouncil/version.json BUILD_DIR=build/ourcouncil
```

Estos comandos son para Mac. La
[guía para compilar](https://github.com/blairq/broadcast-appliance/blob/master/docs/es/compilar.md) dice qué
herramientas hacen falta antes y los pasos para Windows.

## Conviene saber

- **La ventana está en español y en inglés.** Al asistente le podés escribir en tu idioma.
- **El asistente usa una cuenta tuya:** Claude o Google Antigravity o, en «Avanzado», OpenCode o una clave de
  API. Todo lo demás anda sin él.
- **Es una beta.** Ensayá con tus equipos y tu conexión antes de algo importante.

## Cómo está hecho

OurCouncil es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
