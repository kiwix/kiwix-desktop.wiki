# Kiwix Desktop 2 Design Concept
## About this document
Please be aware that this document is work in progress and will be updated regularly.

## Minimum Viable Product (MVP)
### Typography
- Typeface Choice on Windows: Segoe UI (native)

### Design
- Layout grid: Based on a 1024px to make it as accessible as possible
- Baseline grid: Design bases on an 8px baseline grid
- Design approach: Smallest resolution first (similar to mobile first), if it works with not a lot of space, it also works with a lot
- App design tested in low resolutions (Tool: SwitchResX)
- Min Font Size (16px)
- Keyboard accessible
- Click/tap targets at least 40x40px (makes it accessible for touch screens as well)

### Tabs
- Adding Favicon to tabs, high importance to orient if multiple tabs are open
- Define min width of tabs (Chrome as Example)
- Show tab bar only when there are open tabs
- Navigate with keyboard shortcuts (switch with ctrl + 1 etc.)
- Move tabs (e.g. with ctrl + alt + arrows)

- [ ] Design: Sticky tabs
- [ ] Design: Empty Tab State

### Bookmarks
- Bookmark stars appear as soon as an article has been loaded, it replaces the search icon (magnifier glass) on the left side of the address bar
- The current page can be favorited with the star icon in the address bar
- A filled star (yellow) indicates that a bookmarks has been added previously, if it hasn’t been added previously, the star is filled white
- Current bookmarking system allows folders and links

- [ ] Design: Reading list instead of bookmarks
- [ ] Design [maybe]: Change the icon to add (+) instead of star?

### TOC
...

### Sidebar
- Pushes content aside in a responsive way (got to demonstrate it)

### Search
#### Main Search
- Default search across all books (can be filtered) see chapter „Search Filter“
- After typing, the address bar auto suggests relevant search results (I’ll leave the complexity of the search up to Mathieu but I’m happy to consult) here
- Search results can be selected by mouse or keyboard and return takes users to the respective page
- Kiwix search should work similar to a search engine or file search, we don’t want to bother users with settings.
- This requires that the search experience needs to be smart and group search results
- Searches across favorites and search history
- Open application with last opened book
- MULTI ZIM SEARCH with current concept
- Searches x too
- [ ] Design: Empty state of search field? What is displayed when there are no books added yet? What is display when the search field is clicked on? Bookmarks? Recent search? Safari displays bookmarks and frequently visited. Chrome and FF don’t use the pattern.

#### Search Filter
- Default Search -> All books
- Show active filter number when a filter is set
- The goal is to find content and not bother users with settings
- Once a filter is set, it remembers the choice
- If a user specifically opens a book from a library, it automatically applies the filter for that respective book

### Library
- Download indicator in toolbar when downloading a new book
- [ ] How to open a book? 
- [ ] How to download a book?

### Settings
- Menu Bar: Visible on mouse over by default, maybe provide a setting to have it always visible

## Future / Feature ideas
- [ ] Browsing history? Similar to web browsers? E.g. when searching books?
- [ ] Open quickly feature? Similar to a code editors
- [ ] Reading mode, similar to Safari?
- [ ] Enhanced filter capabilities
- [ ] From Stéphane: Export a reading list so as to share it with nearby users. The discussion was about a teacher preparing a curriculum and sharing it with his/her many students