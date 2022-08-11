# Backend Routes

## Notebooks
* GET /api/notebooks/:userId - read all notebooks for user
* POST /api/notebooks/ - make a new notebook
* PUT /api/notebooks/:notebookId - update a notebook title
* DELETE /api/notebooks/:userId/:notebookId - delete single notebook

## Pages
* GET /api/pages/:userId/ - read all of a user's pages (not trash ones) - for search
* GET /api/pages/:userId/notebookId - read all pages of a notebook (not trash ones)
* POST /api/pages/:notebookId - create a new page
* PUT /api/pages/:pageId - update page contents
* DELETE /api/pages/:userId/:pageId - delete page

## Trash
* GET/api/pages/trash - get all pages in trash 
* PUT /api/pages/trash/:pageId - put page in trash 

## Scratches
* GET /api/scratches/:userId - Get the scratch pad
* PUT /api/scratches/:scratchId/:userId - update scratch pad contents

