2021 Google Summer of Code ideas

# [MuseScore](https://musescore.org)

## MEI Support for MuseScore

A proof of concept was done earlier: https://github.com/ahankinson/musescore/tree/export-mei. 

This project will be to develop import and export of MEI from MuseScore. We have support and interest from the MuseScore developers to add this functionality, but we'll be developing it as a MEI community project. 

The first step will be to look at the current state of the MuseScore code and propose an approach for adding MEI support. Ultimately we are looking to 'round-trip' a notation file; first save as an MEI-encoded file, then load an MEI-encoded file, into the application. This will mean digging deep into the data structures within MuseScore, and working with the MEI community to come up with the most appropriate method of representing them. 

*Technology requirements:* C++ and XML a must. Ability to read music notation is strongly desired. Familiarity with git and GitHub-based workflows (pull requests, code reviews, etc.) is also strongly desired.

*Other requirements:* Good communication, ability to effectively plan work, not afraid to reach out if you get into a difficult spot.

*Difficulty:* Medium to hard, depending on your familiarity with the respective technologies.

### Mentors (all have different expertise, and can help you out): 

*From MEI*: [Fabian Moss](https://github.com/fabianmoss), [Johannes Hentschel](https://github.com/johentsch), [Andrew Hankinson](https://github.com/ahankinson), [Laurent Pugin](https://github.com/lpugin); 

*From MuseScore*: [Peter Jonas](https://github.com/shoogle), [Marc Sabatella](https://github.com/MarcSabatella), [Martin Keary](https://github.com/tantacrul).

# Other Ideas and Stretch Goals

## [music21](http://web.mit.edu/music21/)

- Develop MEI Export for music21
- Enhance existing support for MEI Import for music21

## Formats & Compatibility

- Register MEI MIME Type

## Development Tooling

- Fix up unit testing framework (integrate Tido work)
- Write unit tests for core schema
- Develop online validator service