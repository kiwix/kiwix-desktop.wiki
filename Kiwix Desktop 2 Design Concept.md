# Kiwix Desktop 2 Design Concept
## About this document
Please be aware that this document is work in progress and will be updated regularly.

## To discuss
- [ ] Is library and books the right terminology for Kiwix content? It includes content from different source. Also from what I’ve learned from Emmanuel and Stéphane about Kiwix’s vision to be an offline browser for different sources. 

## Minimum Viable Product (MVP)
### General
- If the application is closed with a book open, it should reopen with the last  book opened

### Typography
- Typeface Choice on Windows: Segoe UI (native)

- [ ] Todo (Robin): Evaluate default typeface on Linux (Ubuntu/Fedora)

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
- Pushes content aside in a responsive way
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
#### [How to navigate to, browse and search the library](https://wikimedia.invisionapp.com/d/main#/console/14005283/294126319/preview) (InVision Screen # 12-13)

- As in Kiwix Desktop 1, users can access the library via the library icon the toolbar
- It’s a shortcut and opens a new tab that is called „Kiwix Library“
- The tab will always open as a first tab but can be dragged and dropped by users
- To avoid cluttering the interface: if users clicks the library icon in the toolbar and the „Kiwix Library“ tab has been opened before, it redirects users to the tab that’s already open
- Default view prioritization: 1) Ongoing book downloads / updates 2) Local books 3) Online books that can be downloaded
- Book search:
	- The search functionality is straight forward, typing a term updates the grid view below with matching results (no auto suggestion to keep this simple)
	- The search includes matches from local and online books
	- Local books get listed first when the search term matches
- Book filters:
	- Most important filters can be set on the right side of the library search.
	- All | Local: „All“ displays online and offline books, „Local“ only displays books that have been downloaded before
	- All Languages: After choosing a language (or multiple languages), the book results view gets updated and only shows results from the selected languages
	- All Categories: Similar to the iOS app: Content can be sorted by category, e.g. Wikipedia, Wikivoyage, Wikibooks, etc., multiple categories can be set here
- Display options:
	- Grid view (default) and list view: Lets users switch the view (list view not designed yet, see question below)
	- Sort By: Lets users sort by name, size and release date

- [ ] Todo (Robin): Design of the language and category dropdown. It will work/look similarly to book filter in the toolbar. Goal is to design „1 standard dropdown style to rule them all“, so we don’t have to develop multiple variations of it.
- [ ] Question @Team: Do we need a list view of the books? I’ve added the iconography for list view to the mockups. I suggest to not go down that path for the first version but if you think Kiwix users might miss it, please intervene.
- [ ] Question @Team: What would best fit as a default view once the Kiwix Library has been accessed (Newest book? A-Z? Curated content à la app store (e.g. with a featured section)

#### [Download and open books](https://wikimedia.invisionapp.com/share/76HOSGZDK3H#/screens/294126314) (InVision Screen # 14-17)

- Books can be downloaded by clicking the blue download button
- Once clicked, this button appearance changes to display the download process in percentage (64%) and a loading indicator (spinner)
- To also indicate that a book is currently downloaded, an icon with the status is added to the main toolbar of the app. This makes sure that users are informed about an ongoing download in all views of the app. A click on that icon takes the user to the Kiwix library tab which lists books that are currently downloaded first
- Once a book is downloaded, the blue button changes to a black „Open“ button and a secondary call to action (CTA) is added („Remove“). Both elements indicate that the book is now available offline in the local library
- „Remove“ will remove the book again from the local library
- „Open“ opens the home page of the book in a new tab next the „Kiwix library“ tab and adds a book specific filter to the article search in the app’s toolbar. The user assumption here is that once a user decides to open a specific book, the search should only display results from within the book. The filter in the toolbar however, can be reset at any time

#### [Updating / extending books](https://wikimedia.invisionapp.com/share/76HOSGZDK3H#/screens/294126321) (InVision Screen # 18-20)

- If a book update is available: an „Update“ indicator appears on the top right of a book item
- The update indicator works similar to the „Download“ functionality explained in „Download and open books“: once clicked, the button appearance changes to display status of the update. Also, the app’s toolbar displays the current status of the download.
- Once updated, the book’s meta info „Latest Update“ displays the latest update date, in this case (27 Apr 2018)

- [ ] Todo (Robin): Design a notification system (native notifications on Windows or Linux?) for the user that informs about a finished download? Question @Mathieu: Is it possible to use the native notification system on Windows? Does something like that exist on Linux too and could we use it?
- [ ] Question @Team: I’m not quite sure yet how extensions will  completely work yet but I envision a similar process as for the updates. Do you see any obstacles in treating extensions similar to updates? (from a design perspective, not technical)

#### [Book item information architecture](https://wikimedia.invisionapp.com/share/76HOSGZDK3H#/screens/294126311) (InVision Screen # 21-23)

- A slider element indicated with three dots is located below the most important meta details of a book (File Size, Article Count, Latest Update)
- A click on one of the inactive dots reveals more details (Indexed, Media Count, Creator, Publisher, ID)
- The camera icon on the top left of a book item indicates that the book contains imagery. 

- [ ] Question @Team: It’s currently foreseen that the indicator on the top left only indicates if a book contains pictures. Should we add an indicator, e.g. for other media (video/audio) as well there? A possible solution is also to use a general icon for media, which indicates that the book contains imagery, audio or video
- [ ] Question @Team: Do you agree with the current prioritization of the meta infos of a book or would you suggest another order here? Also appreciate any general feedback about a book item.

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