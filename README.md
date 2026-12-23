**English** · [Español](README.es.md)

<h1 align="center">OurCouncil</h1>

<p align="center">
  <strong>Agenda, seats, votes and report, in one place.</strong><br>
  For councils, legislatures and committees that hold public sittings, with members in the chamber or remote.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="capturas/en/trabajo.jpg" width="860">
</p>

A public sitting has rules, and all of them show: the quorum, who has the floor, which item is being discussed,
how each member voted. OurCouncil keeps the chamber, the agenda and the broadcast in the same window.

## What you can do

- **See the chamber at a glance.** Every seat with its member, who is present and who is speaking, with the quorum
  worked out for you.
- **Work through the agenda.** The item being discussed appears in the on-screen titles and in the report.
- **Keep the speakers' list.** Give the floor to the next person with one click.
- **Vote and show the result.** Open the vote, close it, and the result is in view.
- **Include members who are not in the room.** They join from their browser with a link.
- **Finish with the documents ready.** The report in PDF, the recording on your computer and a page to publish
  the files. You can stream the sitting to YouTube.
- **Ask for what you need in plain words.** "Load the agenda for the sitting", "What majority does this item
  need?". The built-in assistant answers and does it.

## Start from a sitting, not from a blank screen

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="capturas/en/inicio.jpg" width="860">
</p>

| Template | When to use it |
|---|---|
| **Committee meeting** | Case files and committee reports |
| **Public hearing** | Registered speakers, in turn |
| **Government ceremony** | Anthem, speeches and press |

A fourth one, a regular sitting with seats, quorum and roll-call vote, comes ready only in Spanish for now.

Six steps take you from the files to the report: prepare, agenda, check in, hold the sitting, vote, finish.

Four themes change the whole look with one click: Chamber, Flag, Marble and Evening.

<p align="center">
  <img alt="The same start screen in another theme" src="capturas/en/temas.jpg" width="860">
</p>

Check your rules of procedure before relying on remote attendance and voting. The official record is always
the one your secretariat certifies.

## Try it

> [!NOTE]
> There is no installer to download yet. The first one will appear under **Releases** in this repository.
> Until then, you can build it from source.

You need Windows 10 (1809) or later, 64-bit, or a Mac with Apple Silicon and macOS 13.3 or later.
With both repositories side by side:

```bash
git clone https://github.com/broadcast-appliance/ourcouncil.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourcouncil/BASE)"
make deps
make app VERSION_ARCHIVO=../ourcouncil/version.json BUILD_DIR=build/ourcouncil
```

These commands are for a Mac. The
[build guide](https://github.com/blairq/broadcast-appliance/blob/master/docs/en/building.md) lists the tools you
need first and the steps for Windows.

## Good to know

- **The interface comes in English and Spanish.** You can write to the assistant in your own language.
- **The assistant uses an account of yours:** Claude or Google Antigravity, or, under "Advanced", OpenCode or
  an API key. Everything else works without it.
- **This is a beta.** Rehearse with your own equipment and connection before anything important.

## How it is made

OurCouncil is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).
