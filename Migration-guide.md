1. Add `shared` module to the Android project.
2. Setup CI to build your app with included `shared` module
3. Make sure that you app unit tests are executed with those placed in `shared`.
4. Rename you `app` directory to `androidApp`
5. Migrate string resources https://www.jetbrains.com/help/idea/tutorial-work-with-structural-search-and-replace.html
6. Move @Preview to separate files, since @Preview it's not available in common sources  
