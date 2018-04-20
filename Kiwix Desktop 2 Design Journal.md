# Kiwix Desktop 2 Design Journal
## About this document
This document is work in progress and will be updated regularly. I’ll try to keep these notes as comprehensible as possible but it might occur that context might miss here and there.

## 2018-04-20 | Design Day
### Questions
- [ ] What typeface should we use on Linux? Default typeface?

### Done
- Stars/Favorites: Changed favorites treatment so it works well together with having a filter on the right side. Favorite stars appear if an article has been loaded and replace the search icon in the address bar
- Grouped search suggestions: I updated the search dropdown with grouped search suggestions. One is "Kiwix search" and the other "Favorites and History". Naming / labeling of favorites to be discussed. We’ve talked about incorporating a reading list in our dedicated design meeting last week. Bookmarks / reading lists will be treated at a later stage since it’s not defined as priority. 
- Book Filtering and Iconography: I changed filter pattern according to design review feedback with the foundation. Changed it because active filters would be hard to indicate with the previous pattern + it’s a secondary action.

### Up Next
- Library and Download of Books 
- Search result page 
- Settings 
- Toolbar (Full Screen Mode etc.)
- Table of Contents Treatment

## 2018-04-18
### WMF Design Review
- Check what’s been presented in the [Reading Design Review on Etherpad](https://wikimedia.invisionapp.com/share/FVGYXOR873D)
- Notes from Design Feedback:
	- Rita: Filter after search, mentions filtering on Foursquare, which indicates Filter functionality
	- Alex: If a filter’s been set, a possible pattern is to show hidden search results in the search dropdown after the search results within a book
	- Nirzar: Showed a draft of filtering on the right of the search which shows number of active filters (1 | Filter)