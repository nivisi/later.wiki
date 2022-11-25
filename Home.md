Welcome to the **later** wiki!

### Repository

- We follow [this commit guide](https://cbea.ms/git-commit/);
- We have all the tickets in this repo;
- GitHub actions are used for CI/CD pipelines;
- For branch names, we're using [this tool](https://branch-name-generator.sbyte.dev). Also see [How to setup a ticket?](https://github.com/nivisi/later/wiki/How-to-setup-a-ticket%3F)

### Project
This project is created using [clean architecture](https://github.com/nivisi/later/wiki/Clean-Architecture-Implementation).

### Core Dependencies
- [BLoC](https://pub.dev/packages/flutter_bloc) as a state management;
- [get_it](https://pub.dev/packages/get_it) + [injectable](https://pub.dev/packages/injectable) as a DI container;
- [Isaar](https://pub.dev/packages/isar) as a database;
- [AutoRoute](https://pub.dev/packages/auto_route) as a navigation system.