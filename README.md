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
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

A public sitting has rules, and all of them show: the quorum, who has the floor, which item is being discussed,
how each member voted. OurCouncil keeps the chamber, the agenda and the broadcast in the same window.

## What you can do

- **See the chamber at a glance.** Every seat with its member, who is present and who is speaking, with the quorum
  worked out for you.
- **Draw your own room.** Semicircle, horseshoe, facing benches, rows or table; then drag each seat to its place. The same
  room shows at the desk, on the vote board and on the page.
- **Work through the agenda.** The item being discussed appears in the on-screen titles and in the report.
- **Keep the speakers' list.** Give the floor to the next person with one click.
- **Use the Bosch microphones on the seats.** If your chamber has them, opening one brings up the name and the camera
  of whoever is speaking. In a closed sitting they show nobody. So far it is tested with simulated equipment.
- **Vote seat by seat.** Roll call, show of hands or secret, with the majority each item needs. It tells you
  whether it is enough before announcing, will not go on with a vote missing, and records who broke a tie.
- **Take a break without surprises.** During a recess a card shows the return time and the sound is cut. In a closed
  sitting, recording and transcription stop as well.
- **Keep what was said in writing.** With one button, what is said goes to a text file and shows as captions on the stream.
- **Take care of visitors.** If a school comes, you can cover the faces in the public on the stream and keep the members
  in view. It is not infallible: it may miss one.
- **Include members who are not in the room.** They join from their browser with a link.
- **Let anyone find what was decided.** The page searches by street, topic or file, in this sitting and in the earlier
  ones you published. It shows how each seat voted and opens the video at that moment.
- **Finish with the documents ready.** The minutes in PDF, with attendance, times and how each one voted, and the recording on your computer. You can stream the
  sitting to YouTube.
- **Ask for what you need in plain words.** "Load the agenda for the sitting", "What majority does this item
  need?". The built-in assistant answers and does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

<p align="center">
  <img alt="The page the audience opens on their phone or computer" src="docs/screenshots/en/page.jpg" width="600">
</p>

## Start from a sitting, not from a blank screen

| Template | When to use it |
|---|---|
| **Regular sitting** | Seats, quorum and roll-call vote |
| **Committee meeting** | Case files and committee reports |
| **Public hearing** | Registered speakers, in turn |
| **Government ceremony** | Anthem, speeches and press |

Seven steps take you from the files to the report: prepare, members, agenda, check in, hold the sitting, vote, finish.

Four themes change the whole look with one click: Chamber, Flag, Marble and Evening.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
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
