# Ways to Play

There are a bunch of options to play Quest Command. Web is the fastest way to jump in and try it, and Java Jar is the main target.


## Android

> This version was essentially an experiment and I haven't touched it in years. It most likely won't work.

Clone the [repo](https://github.com/ManApart/quest-command-mobile) and build for android. This version includes 'suggestion buttons' so instead of typing commands you can do basic commands by pressing a series of buttons.

> I may roll this into the multiplatform version eventually, but don't see myself doing it any time soon.

## Docker

Grab the image from [docker hub](https://hub.docker.com/repository/docker/manapart/quest-command) and run `docker run -it manapart/quest-command:dev`

> This image is updated on pushes to master but it isn't frequently tested

## Java Jar



### In your Terminal

### In a GUI Terminal


## Web

- No saving or loading
- Reduced performance
- Less tested and polished



### Running
Try any one of the below: 

A) Grab a release from [github](https://github.com/ManApart/QuestCommand/releases) and run `java -jar ./quest-command-jvm-dev.jar`

B) Grab the image from [docker hub](https://hub.docker.com/repository/docker/manapart/quest-command) and run `docker run -it manapart/quest-command:stable`

C) Clone the project and build it.
```
./gradlew build
java -jar ./build/libs/quest-command-jvm-dev.jar
```

