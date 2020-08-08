This is a preliminary page describing the steps to build the application on your own.

# Necessary tools

To build the application yourself you should follow these steps:

- Install Android Studio (or just the Android SDK alone)
- Clone the repo somewhere in your system
- ./gradlew build

That's it!

# Dependencies

The following dependencies are pulled from jitpack:

| group | package | version | repository | jitpack
|-------|---------|---------|------------|---------
| com.github.freenet-mobile | mantissa | 0.0.3 | [repository](https://github.com/freenet-mobile/mantissa/) | [jitpack](https://jitpack.io/#freenet-mobile/mantissa)
| com.github.freenet-mobile | lzmajio | 0.95.4 | [repository](https://github.com/freenet-mobile/lzmajio/) | [jitpack](https://jitpack.io/#freenet-mobile/lzmajio)
| com.github.freenet-mobile | onion-common | 0.0.3 | [repository](https://github.com/freenet-mobile/onion-common/) | [jitpack](https://jitpack.io/#freenet-mobile/onion-common)
| com.github.freenet-mobile | onion-fec | 0.0.3 | [repository](https://github.com/freenet-mobile/onion-fec/) | [jitpack](https://jitpack.io/#freenet-mobile/onion-fec)
| com.github.freenet-mobile | freenet-ext | 0.60.3 | [repository](https://github.com/freenet-mobile/freenet-ext/) | [jitpack](https://jitpack.io/#freenet-mobile/freenet-ext)
| com.github.freenet-mobile | fred | 1486.3m | [repository](https://github.com/freenet-mobile/fred/) | [jitpack](https://jitpack.io/#freenet-mobile/fred)

All these were extracted from [freenet/contrib](https://github.com/freenet/contrib) and put on their own repositories.
