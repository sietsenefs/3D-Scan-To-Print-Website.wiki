# Welcome to the 3D-Scan-To-Print-Website wiki!


## Goal
This website is made to visualize 3D designs / scans on the web and to let users give feedback on top of those 3D models.<br>
By doing this it will be easier and faster to share and get feedback on 3D models.

The goal is to make a working website where users can add annotations like in a pdf document only now it will be added in 3d space they will also be able to put text in there or just write text without a annotation.

all those annotations and messages will need to be stored in a database so both parties can view and incorporate the feedback and then upload a new version of the design.



## Tools
The tools used for this website are:
* Programming languages: HTML, CSS, JavaScript and PHP
* Framework: [Laravel Framework 8.9.0](https://laravel.com/)
* Library's: [Google Model viewer](https://modelviewer.dev/), [Bootstrap](https://getbootstrap.com/) and [jQuery](https://jquery.com/)


* Sharing: [Github](github.com)


## Examples:

> * Basic model viewer
> <img src="https://github.com/sietsenefs/3D-Scan-To-Print-Website/blob/main/readmeIMG/modelviewer_phone_case.PNG" alt="basic model viewer" width="auto" height="300px">
<br>
<br>

> * Model viewer showing 3d print (model is really complicated so performance is not great needs to be improved)
> <img src="https://github.com/sietsenefs/3D-Scan-To-Print-Website/blob/main/readmeIMG/modelviewer_3dprint_benchy.PNG" alt="model viewer showing 3d print" width="auto" height="300px">
<br>
<br>


> * Model viewer with multiple tabs for multiple models and a comment / reply system
> <img src="https://github.com/sietsenefs/3D-Scan-To-Print-Website/blob/main/readmeIMG/modelviewer_simple_design.PNG" alt="simple model viewer design" width="auto" height="300px">


## Task list

Here are some things that are already added and what needs to be added in the future

### General
- [x] setting up a basic website for 3d models
- [ ] make custom pages for different projects
- [ ] make a good designed so the website looks good (first everything needs to be working)

### Model viewer
- [x] add google model viewer
- [x] add function to add annotations on click with text
- [ ] save those annotations with a database
- [ ] add models to the page by drag and drop and have them integrated in the site with the database

### Comment reply system
- [x] add simple comment reply for looks
- [ ] make a working comment reply system
- [ ] save those comment / replies in a database