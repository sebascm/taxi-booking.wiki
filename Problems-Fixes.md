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