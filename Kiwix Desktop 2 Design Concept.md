# Kiwix Desktop 2 Design Concept
## About this document
Please be aware that this document is work in progress and will be updated regularly.

## To discuss
- [ ] Is library and books the right terminology for Kiwix content? It includes content from different source. Also from what I’ve learned from Emmanuel and Stéphane about Kiwix’s vision to be an offline browser for different sources. 

## To be incorporated into MVP
- Design
	- Font choice on Linux

- Library
	- [x] Define Interaction model
	- [x] Update a book
		- [x] Indicator: Book update available
		- [x] Indicator: Book update downloaded
		- [ ] Can we treat extensions the same? (question to the team)
	- [x] Remove item from the library
	- [x] View
		- [x] List view icon
		- [x] Grid view icon
		- [x] Grid view
		- [x] List view
	- [x] Download of books
		- [x] Download indicator in toolbar
		- [x] Define what happens when you click on download
	- Sort
		- Name
		- Size
		- Featured books
		- Release date
	- Search / Filter
		- Name
		- My library / library store
		- Language
	- Browse book library
		- Downloaded books show first
	- Open a book from library
	- Book categories
	- Book IA
		- Title
		- Image
		- Size
		- Download status (downloaded / not downloaded)
		- Author
		- Publisher
		- Language
		- Created
		- Number of articles

## Minimum Viable Product (MVP)
### General
- If the application is closed with a book open, it should reopen with the last  book opened

### Typography
- Typeface Choice on Windows: Segoe UI (native)

### Design
- Layout grid: Based on a 1024px to make it as accessible as possible
- Baseline grid: Design bases on an 8px baseline grid
- Design approach: Smallest resolution first (similar to mobile first): if it works on smaller screens it works on bigger screens as well
- App design is constantly being tested in low resolutions (Tool: SwitchResX)
- Min Font Size (16px)
- Keyboard accessible
- Click/tap targets at least 40x40px (makes it accessible for hybrid devices with touch screens)

- [ ] Todo (Robin): Unify enabled state of icons. Elements to consider:
			- Sidebar
			- Download
			- Library
			- Settings

### Tabs
- Adding Favicon to tabs, high importance to orient if multiple tabs are open
- Define min width of tabs (Chrome as Example)
- Show tab bar only when there are open tabs
- Navigate with keyboard shortcuts (switch with ctrl + 1 etc.)
- Move tabs (e.g. with ctrl + alt + arrows)

- [ ] Todo (Robin): Sticky tabs design
- [ ] Todo (Robin): Empty Tab State design
- [ ] Todo (Robin): Usage of Language 639-1 ISO Codes to recognize tabs from a certain source (currently applied when opening a book from the library)

### Bookmarks
- Bookmark stars appear as soon as an article has been fully loaded. It replaces the search icon (magnifier glass) on the left side of the address bar
- The current page can be favorited with a star icon in the address bar
- A filled star icon (black) indicates that a bookmark has been added previously. If it hasn’t been added previously, the star is filled white (default)
- Current bookmarking system allows folders and links

- [ ] Todo (Robin): Reading list instead of bookmarks concept/design. Also, change iconography to something that fits the „reading list“ functionality more (star icon won’t work anymore)

### Toolbar
- Contents
	- Show the previous page
	- Show the next page
	- Show/hide sidebar
	- Open library
	- Open settings
	- Print
	- Zoom in / Zoom out (increase / decrease) text size
	- Full screen mode (show/hide toolbar)
		- If toolbar is hidden, it reveals the toolbar on mouse over (similar to Google Chrome’s behavior)
		- The tab bar stays visible all the time (also in full screen)
	- If viewport size is narrow, functionalities/icons that don’t fit the available space are grouped within show/hide „more“ panel 

- [ ] Todo (Robin): Define behavior of show/hide „more panel“ and deliver visual design for it

### TOC
- [ ] Todo (Robin): TOC design/concept

### Sidebar
- Pushes content aside in a responsive design way
- Currently contains reading lists and table of contents

### Address bar
#### Search
- Default search across all books (can be filtered) see chapter „Search Filter“
- After typing, the address bar auto suggests relevant search results (I’ll leave the complexity of the search up to Mathieu but I’m happy to consult) here
- Search results can be selected by mouse or keyboard and return takes users to the respective page
- Kiwix search should work similar to a search engine or file search, we don’t want to bother users with settings.
- This requires that the search experience needs to be smart and group search results
- Searches across favorites and search history

- [ ] Todo (Robin): Empty state of search field? What is displayed when there are no books added yet? What is display when the search field is clicked on? Bookmarks? Recent search? Safari displays bookmarks and frequently visited. Chrome and FF don’t use the pattern.
- [ ] Todo (Robin): No search results, suggest to download books via media library

#### Filter
- Default Search -> All books
- Show active filter number when a filter is set
- The goal is to find content and not bother users with settings
- Once a filter is set, the app remembers the choice
- If a user specifically opens a book from a library, it automatically applies the filter for that respective book. If only 1 book is selected as a search source, the interface displays the name of the book (e.g. Wikipedia EN)

### Library


### Settings
- [ ] Todo (Robin): Settings to be defined/discuss with the Kiwix team
- [ ] Todo (Robin): Concept/Design of the Settings panel. Also think about a menu bar (a Windows classic and still going strong). Maybe make it visible on mouse over by default, maybe provide a setting to have it always visible


## Future / Feature ideas
- Browsing history? Similar to web browsers? E.g. when searching books?
- Open quickly feature? Similar to a code editors
- Introduce ratings for contents in „store“
- Reading mode, similar to Safari?
- Enhanced filter capabilities
- Customizable toolbar, possibly featuring an icon for
	- History
	- Favorites
	- Library
	- Tab overview
	- Zoom
	- Print
	- Settings
- From Stéphane: Export a reading list so as to share it with nearby users. The discussion was about a teacher preparing a curriculum and sharing it with his/her many students