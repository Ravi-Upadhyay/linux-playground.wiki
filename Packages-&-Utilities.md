## Linux - Packages & Utilities

> This page contains information about packages & utilities which can be used to make life easier.

___

## Index

- Cheat sheet
- Packages & Utilities
  - QPDF - Utility to work with pdf
    - Encrypt, Password protect pdf file

___

## Cheat sheet:

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |Work with pdf files|`qpdf --help=<topic>`   | Provide all help for particular topic | `pwd --help=encryption`| qpdf utility provides various functionalities to work with pdf files.|


___

## Packages & Utilities:

### QPDF - Utility to work with pdfs:

The  qpdf  program  is used to convert one PDF file to another equivalent PDF file.  It is 
capable of performing a variety of transformations such as linearization  (also  known  as 
web  optimization  or fast web viewing), encryption, and decryption of PDF files.  It also has many options for inspecting or checking PDF files, some of which are useful  primarily to PDF developers.

[For more details : https://qpdf.readthedocs.io](https://qpdf.readthedocs.io/en/stable/)

#### Encrypt, Password protect pdf files:

#### qpdf:
```bash
sudo apt install qpdf

// Help about topic encryption
qpdf --help=encryption
```

___