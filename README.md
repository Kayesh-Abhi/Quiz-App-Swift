# Hero Quiz for iOS

A Swift and UIKit quiz project with Marvel, DC and mixed-question categories. The player selects a category and level, answers multiple-choice questions, then sees a results screen. The interface uses storyboards and segues to move between screens.

## Explore the flow

| Stage | Implementation |
| --- | --- |
| Enter the quiz | [Main screen](Hero%20Quiz%20test/Hero%20Quiz%20test-02/MainViewController.swift) and [category selection](Hero%20Quiz%20test/Hero%20Quiz%20test-02/HomeViewController.swift) |
| Select a level | [Marvel levels](Hero%20Quiz%20test/Hero%20Quiz%20test-02/MarvelLevelsViewController.swift) shows how unlocked levels are displayed and the selection is passed to the quiz |
| Answer questions | [Mixed-category controller](Hero%20Quiz%20test/Hero%20Quiz%20test-02/RandomViewController.swift) handles answers and advances to the next question |
| See the result | [Points screen](Hero%20Quiz%20test/Hero%20Quiz%20test-02/PointsViewController.swift) receives the score and passes progress to the next screen |

## Open the project

On macOS, open `Hero Quiz test/Hero Quiz test-02.xcodeproj` in Xcode, select an iPhone simulator and run the app. The [main storyboard](Hero%20Quiz%20test/Hero%20Quiz%20test-02/Base.lproj/Main.storyboard) shows the navigation between controllers.

A manual check is to finish a level and follow the result back to the category’s level selector. Scoring and navigation currently have no automated tests in the repository.
