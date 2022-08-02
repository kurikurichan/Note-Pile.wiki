# Backend Routes

## Notebooks
* GET /api/notebooks/ - read all notebooks
* POST /api/notebooks - make a new notebook
* PUT /api/notebooks/:notebookId - update a notebook title
* DELETE /api/notebooks/:userId/:notebookId - delete single notebook

## Pages
* GET /api/pages/:notebookId - read all pages of a notebook (not trash ones)
* POST /api/pages/:notebookId - create a new page
* PUT /api/pages/:pageId - update page contents
* DELETE /api/pages/:notebookId/:pageId - delete page

## Trash
* GET/api/pages/trash - get all pages in trash 
* PUT /api/pages/trash/:pageId - put page in trash 

## Scratches
* GET /api/:userId/scratches - Get the scratch pad
* POST /api/:userId/:scratchId - create scratch pad (note- this only happens on user creation)
* PUT /api/:userId/:scratchId - update scratch pad contents

