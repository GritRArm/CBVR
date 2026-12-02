# CBVR - content-based video retrieval

Find **where a picture or a video clip appears** in a video library, even after edits such as cropping,
re-compression, colour changes, mirroring, logos or picture-in-picture. The same index also answers **text
descriptions** ("two people walking on a beach at sunset").

CBVR is an offline, self-contained package for Windows and Linux (x64). It runs on the CPU, includes its own Python,
libraries and models, and needs no internet connection: a command-line tool and a web service for a whole network
(accounts with admin approval, groups and folders, upload, picture / clip / text search, playback at the matched
second).

## Download

**[Release v1.0](https://github.com/GritRArm/CBVR/releases/tag/v1.0)**: one file, `CBVR_v1.0.7z` (546 MB, 545,967,226 bytes).

SHA-256: `e8b2bc0516728937fad1c763e51908d0ceabbf3cdb189bb8bc884cf20b99797d`

1. Extract it to a short path (`C:\CBVR` or `~/CBVR`): Windows 11 *Extract All*, Windows 10 with
   [7-Zip](https://www.7-zip.org), Linux `7z x CBVR_v1.0.7z`.
2. Run `selftest.bat` (Windows) or `./selftest.sh` (Linux) inside `CBVR_project`; it ends with `ALL GOOD`.
3. Read the manuals in `CBVR_project/docs/manuals/` (PDF, and Word to edit): start with the Installation Guide `CBVR-INS.pdf`; the
   Administrator Manual `CBVR-ADM.pdf` and the User Manual `CBVR-USR.pdf` cover daily use. `README.md` inside the
   package is the short technical guide. The archive also holds two separate projects that CBVR does not need:
   `speech_android_kit_shared.7z` (an Android speech kit) and `SpellCheck-v1.0.0.zip` (release v1.0.0 of
   [SpellCheck](https://github.com/GritRArm/SpellCheck)).

Linux: x86-64 with glibc 2.28 or newer (tested offline on Ubuntu 20.04, Debian 12 and AlmaLinux 8).
Windows: 64-bit (the Visual C++ runtime DLLs are included; tested on a Windows PC by the owner).

## Paper

*One Index for Search by Example and by Description: Self-Supervised Embeddings, a Learned Text Bridge and
Compressed Graph Search for Content-Based Video Retrieval*, Matthew Sliger (NSI) and Jacob Yi (GSU).
The PDF, a Word version and slides are inside the package (`CBVR_project/paper/`).

## Source code

This repository holds the public releases only; the source code is maintained privately.

Third-party components in the package keep their own licences (DINOv2: Apache-2.0; TransNetV2; TinyCLIP; Python and
its libraries); the Blender open movies used in the experiments are CC-BY, © Blender Foundation.
