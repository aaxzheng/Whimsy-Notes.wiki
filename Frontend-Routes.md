# Frontend Routes
## Root Layout
* Root
  * App
    * Sidebar
    * Main Components

`Main Components` include the below routes which consists of the note index and text editor
* `/`
  * Homepage / Splash
* `/login`
  * SessionForm
* `/logout`
  * SessionForm
* `/notes`
  * NoteIndex
    * NoteIndexItem
* `/notes/:noteId`
  * NoteForm  -- This will handle both showing and editing the note since the note is just one persistent text form
* `/notebooks`
  * NotebookIndex
    * NotebookIndexItem 
* `/tags`
  * TagsIndex
    * TagsIndexItem



