## Introduction
This overview includes some information about Christoph Fabritz' MIDI parsing library and the helper/utility classes provided by `roaring-fangs-unity`.

The source code for the MIDI parsing library is located in `/.Projects/MIDI-parser-master/` and is intended to be built separately. The VS solution `/.Projects/Libraries.sln` builds into a subdirectory of `/Assemblies/` dependent on the current build configuration. The `/Assemblies/` directory includes prebuilt libraries for this library, but building them from source should be as simple as opening the solution and pressing build.

It is recommended that you build a single DLL for all CPUs and OSes as this makes things a lot easier to keep track of. But you have the option to build separate ones and change the platform settings in Unity.

## Intro to MIDI and the File Format
TODO

## MIDI-parser
This library basically just what it says. It can parse a MIDI file into its data structures and that's just about it.

## RoaringFangs.Formats.MIDI
`RoaringFangs.Formats.MIDI` is a namespace containing several helper libraries for working with MIDI data. It contains helpers for extracting specific types of events from MIDI tracks as well as methods for seeking events at a specific time (in quarter notes). Most of everything found here is being developed for _Punky Town_.