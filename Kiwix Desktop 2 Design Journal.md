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
- Updated the [InVision Prototype link](https://wikimedia.invisionapp.com/share/RFHCLL1J4CG#/screens) and screens to match the changes mentioned above
- Created [Kiwix Desktop 2 Design Concept](https://github.com/kiwix/kiwix-desktop/wiki/Kiwix-Desktop-2-Design-Concept) and [Kiwix Desktop 2 Design Journal ](https://github.com/kiwix/kiwix-desktop/wiki/Kiwix-Desktop-2-Design-Journal)on Github document to be fully transparent about the design process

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

# 2018-03-20
## Open Questions to Emmanuel / Matthieu
> What is the vision (mission statement) of Kiwix for the next few years? What is planned in regards to the app portfolio? Which features are in the pipeline? Would be valuable information to consider while designing the „new generation“ of Kiwix Windows apps.

- Increase available content and quality that can be used with Kiwix. Today, there are 2’000 ZIM files available, in a year, there will be 10’000.
- In terms of content, there will be topic specific ZIM files available (e.g. for math or chemistry)
- For the next 18 months, a key goal is to optimize user experience in all Kiwix apps
- Wikipedia is of high priority to Kiwix. The goal is to split Wikipedia’s ZIM file content into smaller parts
- Another thing to mention is the dynamic of the MediaWiki platform and collaborate with Wikis that use the open source software.
- Incorporate the possibility to incorporate ZIM extensions and updates. ZIM extensions allow to add content to existing ZIM files. ZIM updates allow to update content in existing ZIM files
	- [ ] @kelson42 and @mgautierfr are going to clarify if the technology is available or not.

> Is there a use case for readers that switch devices? E.g. look up an article on Desktop then continue to read on Mobile? Any plans to incorporate a sync service that checks which libraries have been downloaded on a platform? (or would it not comply with Kiwix’s whole „offline philosophy“?)

No there’s no plan to incorporate syncing in the near future.

> Do you have any specific new features in mind for Desktop V2? Or feedback requests from users that stand out? (related: Emmanuel’s user feedbacks)

- Adding the Table of Contents (TOC) to the ZIM file by adding JS API. Currently it’s not possible to see the TOC of a ZIM file on Desktop. It’s a side panel on iOS and Android.
- Emmanuel is going to list the most important feature requests for Kiwix Desktop 2 on the [Github Features Wiki](https://github.com/kiwix/kiwix-desktop/wiki/Features)
- [As documented in the Kiwix 2 Desktop Brainstorming](https://docs.google.com/presentation/d/1K5kZLoD80wMFAEE6ko3J9RanDOYAodqZTvbqb260hFI/edit#slide=id.g3545fc4e82_0_0): Open links in the default browser should be fixed as well (more of a bug fix than a feature)

> Is it possible to load mobile styles when viewport size is below a certain width? E.g. for Wikipedia. Noticed that it’s using Desktop styles. Not sure if this is a path we want to go down though since apps should be responsive by design.

> Are there specific constraints with Qt you already know about upfront? From the first glance at the link Emmanuel provided today it seems like a lot is possible!

> What typefaces can we use for the Windows / Linux app? Can we include an (open source) typeface in the installer or do we have to rely on a system font?

> Do we have existing Kiwix style conventions that need to be considered?

> Do we have stats, analytics for Kiwix apps on different platforms? (downloads/installs per platform, daily active users, session duration, etc.)

> About existing resources, is there an icon library from iOS or Android that could be reused for the Windows app?
 No newline at end of file
