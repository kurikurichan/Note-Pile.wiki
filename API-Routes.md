# Backend Routes

## Notebooks
* GET /api/notebooks/ - read all notebooks
* POST /api/notebooks - make a new notebook
* PUT /api/notebooks/:notebookId - update a notebook title
* DELETE /api/notebooks/:userId/:notebookId - delete single notebook

## Pages
* GET /api/pages/:notebookId - read all pages of a notebook (not trash ones)
* GET/api/pages/trash - get all pages in trash 
* POST /api/pages/:notebookId - create a new page
* PUT /api/pages/:notebookId/:pageId - update page contents
* DELETE /api/pages/:notebookId/:pageId - delete page

## Scratches
* GET /api/:userId/scratches - Get the scratch pad
* POST /api/:userId/:scratchId - create scratch pad (note- this only happens on user creation)
* PUT /api/:userId/:scratchId - update scratch pad contents

