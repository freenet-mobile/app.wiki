This is a preliminary page describing the steps to build the application on your own.

# Necessary tools

To build the application yourself you should follow these steps:

- Install Android Studio (or just the Android SDK alone)
- Clone the repo somewhere in your system

# Installing dependencies

- Go to https://github.com/settings/tokens and generate a "personal access token"
  - This is necessary to download dependencies (just one, [Fred](https://github.com/desyncr/fred/packages/298932)) from Github Package Registry
  - More info here: https://docs.github.com/en/packages/publishing-and-managing-packages/about-github-packages#about-tokens

- Configure the following environment variables:
  - export GITHUB_PACKAGE_REGISTRY_USERNAME=<your username>
  - export GITHUB_PACKAGE_REGISTRY_TOKEN=<your personal access token from the previous step>

- ./gradlew build

That's it!