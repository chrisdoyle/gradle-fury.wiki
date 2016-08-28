## I'm getting `buildToolsVersion is not specified` and i have it defined in `gradle.properties`

````
A problem occurred configuring project ':GoogleWrapperSample'.
> Failed to notify project evaluation listener.
   > A problem occurred configuring project ':osmdroid-android'.
      > Failed to notify project evaluation listener.
         > buildToolsVersion is not specified.
         > Cannot add task ':osmdroid-android:install' as a task with that name already exists.
   > Cannot add task ':GoogleWrapperSample:install' as a task with that name already exists.

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output.
````

Solution:
Make sure the following is on all android projects:

`apply from: "${rootDir}/gradle/android-support.gradle"`

And the root build.gradle has the following:

`apply from: "${rootDir}/gradle/maven-support.gradle"`

It's easy to get in copy and paste frenzy over this.


## Where did the cool ascii art come from?

The fist was added from http://ascii.co.uk/art/fist

Or maybe it was here: http://www.ascii-art.de/ascii/def/fist.txt

The text was added from http://www.ascii-art-generator.org/
