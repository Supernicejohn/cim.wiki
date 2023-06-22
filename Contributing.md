I'll gladly accept PRs with new features that mimic Vim's features (best-effort) if the code is similarly styled.
Feel free to make new files and suggest how to better load your part into the program if it is a larger change!

* Until cim _itself_ has `:retab!` this project will solely use tabs for indentation.
* Function names are in the `snake_case` format, and generally short.
* Different parts of the program reside in different files, each file gets a table that is visible program-wide. This means that any implemented feature may use AND RELY on any other implemented feature. Therefore it is best to reimplement smaller snippets that aren't going to change, while firmly relying on the core functionality (tables that are single-characters) for uniform handling.
* Refactoring of old code is welcome.

Other than that, do create GitHub Issues to either assign some new functionality to yourself, or leave it unassigned to make a feature request or bug report.
If this project really gets going and has contributors, there will be a file like `contributors.txt` where everyone can add their preferred username and what they worked on. Testers are more than welcome!

If there are any questions feel free to reach out either here or on computercraft.cc.