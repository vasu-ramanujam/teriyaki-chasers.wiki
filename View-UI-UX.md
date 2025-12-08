# UI/UX Overview
<img width="868" height="856" alt="image" src="https://github.com/user-attachments/assets/973021be-1ec8-4b7d-b969-e86170487d44" />

# UI/UX Design
General Design Links:
* [Top-Level ContentView](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/ContentView.swift)
* [Custom Tab Bar](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/CustomTabBar.swift)
* [Custom UI Styles](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/CustomUIStyles.swift)

The ContentView controls the flow between the different pages that correspond to the main features of our app. The custom tab bar we designed is displayed on every page and can be used to navigate to the different pages at any point in time. The custom styles are just some styling that we abstracted for frequent reuse throughout the entire app.

## Map Screen (home page)
<img width="1566" height="580" alt="image" src="https://github.com/user-attachments/assets/33e9d664-fdfc-4200-a81c-c8bbf4ad6895" />

Users can look around on the map view to see sightings that are live, as well as see "high-volume areas" (HVA) that have had many historical posts in them. Users can select and view pins on the map to see details about the post or HVA. Users can filter the map by live or HVA sightings, as well as filter by species using the search bar. Pins can be added to a route that the user can then use to get directions to the points on the route (in a later flow). 

This screen saw the most changes from our usability tests. We changed the search bar to say "filter by species." Several users were confused about what exactly the search bar did and were unclear that it was a way to filter, so we made it more explicit. We moved the list of selected route pins to the route screen (more details next), in favor of a small check next to selected markers on this screen. This reduced clutter and helped the users navigate the screen better. Lastly, we added a "last updated" line to the screen so that the users were more confident that the sightings were live, as there was confusion about this in testing.

## Route and Directions View
<img width="1200" height="532" alt="image" src="https://github.com/user-attachments/assets/425953d5-b344-42da-ad21-74da44e0320e" />

Here, users can view all of the pins they have added to their route and generate directions to go to these waypoints. Once they have generated these directions, they can navigate to the destination and even use an AR mode to see where the sighting was taken from in real space! Clicking on the pin in AR mode will display information about the sighting to the user.

Having the route pins listed here gives one concise location for the users to find them and modify the route from this screen. During tests, users did not have much trouble with routing features, so we kept it mostly the same. Notably, the route can still be generated from the main map view to reduce the number of clicks needed to start the navigation.

## Identification Page
<img width="1696" height="428" alt="image" src="https://github.com/user-attachments/assets/51676809-3ea8-4c25-8328-9ab82339bc73" />

Here, the users can upload an image or audio of an animal that they see and send it to our backend to classify it. They must have at least one of two types of media, but only one is needed for identification. After identifying the animal, the app will display some facts and info about the animal to the user. Clicking on the post sighting button will take the user to the flow to create a new post (seen later). 

Users had no issues with this part of the UX during testing. As such, we have kept our initial drafts as the users found the flow to be intuitive.

## Creating a Post
GitHub links: ([Post View](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/PostFlowView.swift#L290-L423))
* [Post Sighting Function](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/PostFlowView.swift#L425-L457)
* [View Model for Post Flow](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/ViewModels/PostViewModel.swift)


<img width="680" height="838" alt="image" src="https://github.com/user-attachments/assets/701f9b16-ca26-40d0-89cb-9c3204988188" />

On this page, the users can create a post using the animal they just classified in the previous page. The identification flow moves directly into this flow when the user clicks "Post Sighting." The user can add a caption, remove media from the post, and set the visibility of the post to either "public" or "anonymous."

Our original design had a typo where "public" actually said "private," which confused users. We fixed this, and the rest of the flow for creating a post was intuitive, and our test users had no issues with it.

## Animal Search
GitHub links: ([Search View](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/AnimalSearchView.swift))
* [Initial Search View](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/AnimalSearchView.swift#L9-L71)
* [Search Result View](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/AnimalSearchView.swift#L73-L140)
* [Search Bar View](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/SearchBarView.swift)

<img width="974" height="582" alt="image" src="https://github.com/user-attachments/assets/3c98aba6-2dd6-492f-9317-5bb126dbcc86" />

The animal search page is very simple and allows users to look up a Species of animal and learn about it. By clicking the search bar, users can input the name of an animal (common or scientific), and the app will retrieve facts about it.

In testing, some of the users mentioned thinking the page may have been some kind of filter or functionality other than what it was (although only 1/8 failed to meet the acceptance criteria for using the search). We made the wording of other features in the app clearer so that the functionality of this page is clear.

## User Dashboard
GitHub links: ([Dashboard View](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/UserDashboardView.swift#L20-L116))
* [Flash Card Preview](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/UserDashboardView.swift#L119-L188)
* [Flash Card Screen](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/Views/FlashcardView.swift)
* [View Model for the Dashboard](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/b8d56fc481af9c5636ddad3b23994f04620dbaff/ios/wildlifeFinder/wildlifeFinder/ViewModels/DashboardViewModel.swift)

<img width="1080" height="852" alt="image" src="https://github.com/user-attachments/assets/95560feb-32ad-441a-a8cb-3558f9645e34" />

Last (but certainly not least!), we have our user dashboard. On this page, users can see aggregate stats about their account (number of species seen and total sightings) as well as a log of their sighting posts and a flashcard with generic info for each species they have sighted.

We modified the original design of the flashcard previews. In testing, only 6/8 of users navigated to the flashcards within the acceptance criteria, so we wanted to make them more intuitive. The modified look contains a Wikipedia image of the species and some scribbles that look like text to make it seem more like a flashcard. Additionally, we removed the emoji-style icons we had for the flashcards, as we decided it would be impractical to create an image like that for each species. The result is an intuitive interface with fun stats about the user's history and activity on the app.