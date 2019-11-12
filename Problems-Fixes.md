# Fixes

In this page I will track the errors and the fixes needed to solve them

## Compile errors

- Javax.inject dependency needed
    - Added to pom
- Warning with deprecated class in DataMapper
    - Couldn't fix the warning. I've updated the dependencies associated to the class deprecated but didn't work. I've put a SuppressWarning