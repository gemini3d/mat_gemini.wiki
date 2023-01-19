## Suggested HPC or shared-use system install

If it's desired to have a single "power user" or HPC IT support staff install, we suggest this be done via a group read/write/executable directory.
Example: a group research share directory like "/projects/iono/".

## Prerequisites

An essential aspect of Gemini3D is the ability to install a complex, diverse open-source software stack spanning the C, Fortran and Matlab languages with 
[minimum prerequisites](https://github.com/gemini3d/GEMINI-docs/wiki/minimum-requirements).

## Install details

Build Gemini3D libraries via https://github.com/gemini3d/external

By default, Gemini3D will look for such preinstalled packages. If found, Gemini3D tests each one to see if it's working (e.g. ABI compatible with the compiler and associated libraries).