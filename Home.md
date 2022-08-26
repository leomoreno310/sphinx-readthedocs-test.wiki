## Creating documentation 

This walkthrough will show you how to create and add new documentation to the already existing documentation. The documentation is written in reStructuredText which is a form of Markdown. 

Help with reStructuredText can be found here https://docutils.sourceforge.io/rst.html and a cheat sheet here https://github.com/ralsina/rst-cheatsheet/blob/master/rst-cheatsheet.rst. 

## Folder structure

```
├── docs
│   ├── Makefile
│   ├── make.bat
│   └── source
│       ├── _images
│       │   ├── first_align_pipeline.png
│       │   └── simple_alignment_pipeline.png
│       ├── _static
│       │   ├── AG_logo.png
│       ├── conf.py
│       ├── how_to_guides
│       │   ├── how_to_guides.rst
│       │   └── sections
│       │       ├── batch_processing.rst
│       │       ├── connect_s3_bucket.rst
│       │       ├── debugging.rst
│       │       ├── reading_logs.rst
│       │       └── tool_resource_allocation.rst
│       ├── index.rst
```

- `index.rst` = front page 
- `conf.py` = configuration file for project 
- `_images` = place images here 
  - images can be reference inside of your documentation using `/_images/my_+image.png`
- `how_to_guides` = documentation section 

## Templates 

Templates have been created to help the developer easily start and add documentation. These are found under the `templates` directory. Identify what template you need to add and copy to where you want the new documentation to live. 

For example, if I want to add a new section to the `how_to_guides` called `How to import data`, I will copy `template/section.rst` to `docs/source/how_to_guides/sections/how_to_import_data.rst`. 

## Customizing template 

```
Title
----------------

.. [Enter Description Here]

.. / indicates absolute path and will reference /source
.. image:: /_images/first_align_pipeline.png 
    :alt: Create first project 
.. figure:: /_figures/test.png
    :alt: Figure alt text 

.. [Enter Additional Description]
```

- Title = The name of the subsection that will appear 
- Description = what is this section describing 
- Add corresponding images, figures or videos to help better explain to the user what this section is doing. 

## Adding subsection to how_to_guides

Inside of `docs/source/how_to_guides`, is a file called `how_to_guides.rst`. This file is the main file that brings in all documentation from the `sections` directory. 


Once you are done editing your section, include it here by adding it to the bottom of the include list. 
```
.. include:: sections/how_to_import_data.rst
```

## Adding new section 

Similar to above, you would create a similar folder structure to `how_to_guides`.

```
docs/source/new_section
├── new_section.rst
└── sections
    ├── test.rst
``` 

Next you will edit the `index.rst`, by adding: 
```
new_section/new_section
```

This would cause your new section to be visible on the front page along with any subsequent subsections. 

## Submit Changes 

Once PR has been submitted, an automatic build is deployed so you can preview your changes and confirm they look correct by clicking `Details`. 

![](https://user-images.githubusercontent.com/95832510/186788977-d6c7c774-f550-481e-a54c-243c02197dc5.png)

All documentation will be sent through the usual GitHub PR process. 