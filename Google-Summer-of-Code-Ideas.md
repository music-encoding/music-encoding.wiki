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

[Fabian Moss](https://github.com/fabianmoss), [Johannes Hentschel](https://github.com/johentsch), [Andrew Hankinson](https://github.com/ahankinson), [Laurent Pugin](https://github.com/lpugin); 

In addition, we can put you in touch the development team from MuseScore, who have been supportive of our application.

## Register an MEI Mimetype

The [IANA Media Types](https://en.wikipedia.org/wiki/Media_type) (aka "MIME types") are a registry of common file formats, with the function of allowing computer communication to identify the nature of the data inside of a file that is sent through a communication channel. In particular, MIME types are essential for identifying and negotiating responses in a Linked Data context, such that clients and servers can ensure that each are sending and receiving data that they both can understand.

Following the example of the [Text Encoding Initiative](https://tei-c.org) we would like to register a MIME type for the MEI: `application/mei+xml`. We can use the [TEI application](https://tools.ietf.org/html/rfc6129) as a template. The student will become familiar with writing (and having their writing technically reviewed) in an industry-standard process.

*Difficulty*: Easy

*Requirements*: Solid technical writing; patience with the review process; ability to plan work and to see it through to completion

*Mentors*: [Andrew Hankinson](https://github.com/ahankinson) (Can also put you in touch with colleagues who have gone through this process previously).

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