## New project creation

1. Following initial installation, if you switch to the Doors-Smores view (<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/flame-dark.svg"><img alt="flame" src="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/flame-light.svg"></picture>) you will be presented with the following welcome screen: 
<p align="center"><img src="https://github.com/Niflheim-uk/Doors-Smores-Docs/blob/main/media/No%20recent%20projects.png?raw=true" width="300px"/></p>

2. Select 'Start New Project' (also available via this icon <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/new-folder-dark.svg"><img alt="new-folder" src="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/new-folder-light.svg"></picture>)
3. Use the dialog that appears to navigate to the folder in which you want the new project folder to be created and click 'Select project location' 
4. Enter the project name. This name will be used as the name of a sub-directory within the selected location and will be the Project Name reference on generated documentation.
5. Depending on the project location you will now be asked one of two questions:
    - If the project location is within a sub-directory of a Git repository, you will be asked if you want to use the existing Git repository for version control.
    - If the project location is not within a sub-directory of a Git repository, you will be asked if you want to initialise a Git repository for version control.

Selecting 'Yes' to either of these questions enables [auto-committing of changes](https://github.com/Niflheim-uk/Doors-Smores-Docs/wiki/How-version-control-works-in-Doors-Smores) to the Git repository.

*Note: If using an inherited Git repository, the scope of auto-committing remains within the Doors-Smores project folder. Changes outside of this folder are not included in Doors-Smores commits.*

## New document creation

With a project created an open, you may now create your first document. 

If no document is open, the Smores Document Tree will present a large button for new document creation. 
<p align="center"><img src="https://github.com/Niflheim-uk/Doors-Smores-Docs/blob/main/media/New%20Document.png?raw=true" width="300px"/></p>

Alternatively, the following icon may be used to trigger the New Document creation process <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/new-file-dark.svg"><img alt="new-file" src="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/new-file-light.svg"></picture>

You will be asked the name of your document and then asked to select the [document type](https://github.com/Niflheim-uk/Doors-Smores-Docs/wiki/Document-types). 

*Note: The document type selected affects both the range of content that may be added and the types of tracing that may be applied.* \
*Note: There is no difference between the (Mini) and (Full) variants of a document other than the amount of content in the template*

You have now created your first document in Doors Smores.

## Viewing content
The <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/eye-dark.svg"><img alt="eye" src="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/eye-light.svg"></picture> icon (shown when the mouse hovers over any node within the document tree view) is used to view a document, or part of a document. 

The node selected, and all descendent nodes are displayed in the document view if this icon is clicked. To aid in identifying nodes within the document view a tooltip is displayed and the node highlighted if the mouse hovers over the content for a node for a few seconds.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/tooltip-dark.png"><img alt="tooltip" src="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/tooltip-light.png"></picture></p>

## Editing content
With the document view open, click the node in the document view that you wish to edit. The edit method depends on the category of node selected.
- Single line categories such as headings are updated using an Input Box.
<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/Inputbox-dark.png"><img alt="Inputbox" src="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/Inputbox-light.png"></picture></p>

- Categories that load external files, such as images, trigger the Open File dialog. 

- Categories with multi-line content fields such as 'Text', 'Translation rationale' and 'Expected results' are updated via text boxes within the document view.
<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/Editbox-dark.png"><img alt="Editbox" src="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/Editbox-light.png"></picture></p>

## Tracing content
Tracing is added via the (<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/link-dark.svg"><img alt="link" src="https://raw.githubusercontent.com/Niflheim-uk/Doors-Smores-Docs/main/media/link-light.svg"></picture>) icon on an individual node within the Document Tree view. This opens the Trace view for the selected item, and is not shown on items that are not traceable, such as headings and comments.

With the Trace View open, select 'Add Trace' to add a new trace to the selected item. This will present a selection of appropriate documents within the project which may contain a suitable trace target. Should no such documents exist, a message will be displayed to indicate this fact.

Once the target document is selected, the selection switches to suitable trace targets within the selected document. Should no suitable targets exist, a message will be displayed to indicate this fact.

With the trace target selected, the target item and the viewed item are both updated with the trace to the other item. The category of trace is determined by the types of items linked and their respective documents.