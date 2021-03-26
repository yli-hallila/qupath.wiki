# QuPath Edu (Beta)

## Built with collaboration in mind

QuPath Edu was built with collaboration in mind. A single QuPath Edu server can easily include multiple organizations or faculties, all sharing projects, slides and more, while still maintaining ownership of every single asset.

## Features

### View slides remotely

QuPath Edu adds support for viewing whole slide images* remotely and has built-in features to upload new slides and manage existing ones. Slides can be self-hosted or served from cloud _(currently CSC Allas and AWS S3 are supported)._

_* supports only slides which are supported by OpenSlide, see supported formats [here](https://openslide.org/formats/). QuPath Edu 2.0 aims to support BioFormats and [many more slide types](https://docs.openmicroscopy.org/bio-formats/6.6.1/supported-formats.html)._


### Improved annotations

Annotations can include either a short text answer or a quiz. _QuPath Edu 2.0 aims to add support for proper quizzes and exams, utilizing whole slide images._

_**click for a larger image**_

<a href="https://i.imgur.com/2EY1Q9c.gif">
    <img src="https://i.imgur.com/2EY1Q9c.gif" alt="Text Answer" width="49%">
</a>

<a href="https://i.imgur.com/lg6f5p1.gif">
    <img src="https://i.imgur.com/lg6f5p1.gif" alt="Quiz Answer" width="49%">
</a>

_Image 1: **left**: text answer, **right**: quiz_

### Slide tours

Slide tours is a brand new feature introduced by QuPath Edu. The idea for slide tours came from Youtube videos such as _Shotgun histology_. Teachers can create a guided tour of a slide, presenting different portions of the slide (tissues / cells / structures and so on) to students. Students can use these to study histology or pathology in a guided manner. 

Slide tours support also rich text (including audio and video!).

### Embed rich text to projects

Projects can include rich text, such as text styling, images, videos, embedded PDFs or Word documents.

### Support for Microsoft 365 authentication

Students and teachers can login to QuPath Edu with their existing Microsoft accounts. _QuPath Edu 2.0 aims to add support for more single-sign-on services, such as Google Workspace for Education._

### Management

QuPath Edu has built-in features to manage users, organizations, slides and backups of projects; no additional tools or software is required.

### HTTP API

QuPath Edu includes a HTTP API which allows QuPath Edu to be extended further _(e.g. support for a browser viewer already implemented)_.
