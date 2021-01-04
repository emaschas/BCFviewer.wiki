# Summary

- [BCF Files](https://github.com/emaschas/BCFviewer/wiki#BCF-Files)
- [Overview](https://github.com/emaschas/BCFviewer/wiki#Overview)
- [Installation](https://github.com/emaschas/BCFviewer/wiki#Installation)
- [User manual](https://github.com/emaschas/BCFviewer/wiki#User-manual)
- [Documentation](https://github.com/emaschas/BCFviewer/wiki#Documentation)

## BCF files

**BIM Collaboration Format** (BCF) allows different BIM applications to communicate model-based issues with each other by leveraging IFC models that have been previously shared among project collaborators.<br/>
More specifically, BCF works by transferring XML formatted data, which is contextualized information about an issue or problem directly referencing a view, captured via PNG and IFC coordinates, and elements of a BIM, as referenced via their IFC GUIDs, from one application to another.<br/>
BCF files contain the issues or problems (deisgnated as topics" but not the BIM model itself.

## References
__Description of BCF files and their usage :__<br/>
<https://technical.buildingsmart.org/standards/bcf>

__The BCF file schema is detailed in :__<br/>
<https://github.com/buildingSMART/BCF-XML/tree/master/Documentation>

An example of BCF file is supplied for tests : [Example.bcfzip](../blob/main/Example.bcfzip).

# Overview

`BCFviewer` is a Windows application that reads a BCF file and displays its content in a form.

## Screenshot

Here is a screenshot of the application :
![Screenshot](https://github.com/emaschas/BCFviewer/blob/main/Images/Screenshot.png)

# Installation

1. Dowload the zip file from [Releases](https://github.com/emaschas/BCFviewer/releases).
2. Unzip the file in a dedicated directory.
3. Launch `BCFviewer.exe` located in this directory.

They are built for netcoreapp3.1.

# User manual

## Load a BCF file

Use the `File > Load` menu to load a BCF file in the panel.<br/>
This will remove the previous data from the panel.<br/>
The tree shows the Name of the file, the Topics and their Comments.<br/>
Click on any line to see its details and the picture of the related viewpoint (if provided in the file).<br/>

## Append a BCF file

Use the `File > Append` menu to add the content of an additional file in the panel without removing the previous ones.

# Documentation

The viewer is based on a C# class explained in [these pages](https://emaschas.github.io/BCFviewer/).