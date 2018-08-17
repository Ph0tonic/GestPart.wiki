# Introduction
The aim of this project realised during "HES d'été" is to create a webapp to manage a sheet of music. This app will allow users to upload there music score, find the one they want, print or send it. Il will be realised using the framework Ruby on Rails.

# Author
- Bastien Wermeille

# Deadline
| Date | Target |
|-|-|
| 15.08.18 | Specifications |
| 17.08.18 | Technical specification + HotSpot test |
| 28.08.18 | Use case and sequence diagram & UML and class diagram |
| 07.09.18 | Presentation + Deliverable |

# Functionality
## Basics
### Files
Users can upload his pdf files, search and look at them. During the upload, it must be possible to define which page match which voice. We can download one or more pdf for a music score. Possibility to look at one specific voice of a specific sheet of music.

### Music sheet
Which music piece has some informations like author, arranger, style, name, ...

### Emails
It's some times useful to be able to send some sheets of music to a complementing musician, so we need to be able to send a list of music score with the specific voice via email.

### PDF Generation
Generation of a pdf from a defined list of pieces and instrument voices.

### List of music piece
Creation of a list music piece to ease the use of selection.

## Optional
### Musicians
Management of the musicians with their emails and "Livret de sociétaire".

### Uniform
Keep track of uniforms of the society, every uniform can be lent to a musician.

### Musical instrument
Possibility to manage the musical instrument of the society to know who has which instrument and eventually to be able to know when an instrument has been revised.

# Hot spot
- Getting started with rails
- Defining DataBase
- Pdf generation and management