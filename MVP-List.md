Everbrain, an Evernote clone, lets users create, edit, and search notes that are organized by notebooks and tags.

### 1. Hosting on Heroku (02/09/2018)

### 2. New account creation, login, and guest/demo login (02/10/2020, 1 day)
- Users can sign up, sign in, log out
- Users can use a guest login to demo the app
- Users can't use certain features without first logging in (creating notes, notebooks, and tags)

### 3. Notes (02/12/2020, 2 days)
- Users can create, edit, and delete basic text notes

### 4. Notebooks (02/14/2020, 2 days [Sat-Sun])
- Users can create, delete, and rename notebooks
- Users can add/remove notes to/from notebooks and view all notes in a notebook
- Users can favorite/create shortcuts to notebooks

### 5. Tags (02/16/2020, 2 days)
- Users can create, delete, and rename tags
- Users can add/remove tags to/from notes
- Users can see all notes with a select tag

### 6. Rich-text editing (02/19/2020, 2.5 days)
- Users can format notes using a WYSIWYG rich-text editor, which allows for the below styling and more:
  - changing font type, size, and color
  - bold/italic/underline text
  - attaching images and media to notes
  - inline and block code

### 7. Production README (02/19/2020, 0.5 days)

### Bonus Features
#### Feature 1: Search (2 days)
- Users can search for notes querying by title
- Search results display all notes containing searched text
- Searching function uses debouncing to autocomplete search results

#### Feature 2: Reminders (2 days)
- Users can add/remove date/time reminders to/from notes
- Reminder notifications appear in the "Reminders" notebook section
- Reminders section conditionally appears only if user has active reminders