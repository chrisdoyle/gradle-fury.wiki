# The Bootstrap Paradox

Well it's not really a paradox in this case, it's a helper file to get you up and running with gradle-fury by 
- Asking you a bunch of questions that end up in the pom
- Modifying your build files to have the correct includes for a minimal setup
- Removes itself from your build file

# Using the bootstrap gradle file.

1. Edit your root build.gradle file and add `apply from 'https://raw.githubusercontent.com/chrisdoyle/gradle-fury/master/gradle/encryption.gradle'`
2. run `gradlew hackTime`
3. answer the questions the best you can, you can always change the responses later. They are stored in gradle.properties.

# Next steps

What's next is you should check out the sample projects and how they are organized and what things gradle-fury can do for you.

