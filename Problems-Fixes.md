# Fixes

In this page I will track the errors and the fixes needed to solve them

## Compile errors

- Javax.inject dependency needed
    - Added to pom
- Warning with deprecated class in DataMapper
    - Couldn't fix the warning. I've updated the dependencies associated to the class deprecated but didn't work. I've put a SuppressWarning

## POM enhancements

- Refactor the 6 POMs. I will use this [Maven Plugin](https://github.com/Ekryd/sortpom) that it helps to sort the POMs. You can specify the order of elements.
    - All worked

- Update the dependencies and clean unnecessary ones (if it is needed). Research about some dependencies is needed in order to update them.
    - All plugins were updated to latest stable version but spring had to be updated to latest 1.5.X instead 2.X because it caused compilation failure.

- Add checkstyle and fix the code style.
    - Due to the huge inconsistent code style of this project, I had to customized the Google code style to avoid spend more time.