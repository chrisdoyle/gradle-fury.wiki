# Quality Plugin

The quality plugin automates and preconfigures a lot of the mundane details and gradle pain associated with getting everything to work on BOTH Android and regular Java projects.

# What does it do?

Generates reports from the following tools on Android AND Java projects

 - PMD
 - Findbugs
 - JDepend
 - Checkstyle

# What's the best way to use it?

We use only during a "ci" build because it tends to add some time to the builds. As such, we have a simple if statement in the root build file to toggle it on and off


Runs findbugs, checkstyle, and pmd on all your projects (android and java).
Based off the work [done here](https://github.com/MasonLiuChn/AndroidCodeQuality).

To apply to your project, apply this file under 'allprojects' then copy the files from gradle-fury/config and place it in your project

```
allprojects {
        apply from 'https://raw.githubusercontent.com/chrisdoyle/gradle-fury/master/gradle/quality.gradle'
  }
```

then execute with `gradelw build`

Since the checks can add a lot of time to your build, you probably want to make it optional...

```
 allprojects {
     if (project.hasProperty('profile') && project.profile.split(',').contains("ci")) {
        apply from 'https://raw.githubusercontent.com/chrisdoyle/gradle-fury/master/gradle/quality.gradle'     }
  }
```

Then execute with `gradelw build -Pprofile=ci`
