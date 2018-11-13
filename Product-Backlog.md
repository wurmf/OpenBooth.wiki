All issues should reference a feature mentioned in this backlog.
Features should have a small description.

## Error Handling
A global strategy for error handling should be implemented, which catches `IllegalArgumentException` and `NullpointerException` so the application doesn't crash immediately after such an exception.
- [#49 - Default exception handler](https://github.com/wurmf/OpenBooth/issues/49)

## UI Enhancements
There are several ways to improve the UI including a loading screen when a photo was taken and some indicator that a shot was triggered.
- [#26 - Trigger indicator](https://github.com/wurmf/OpenBooth/issues/26)
- [#25 - Loading screen](https://github.com/wurmf/OpenBooth/issues/25)
- [#39 - Error messages](https://github.com/wurmf/OpenBooth/issues/39)

## Camera support
The application should support various features of DSLR cameras. Most important: Taking shots and previews. Setting properties of the cameras (lightning, auto focus, burst mode etc.) could also be supported.
- [#57 - ImageProducer for real camera](https://github.com/wurmf/OpenBooth/issues/57)
- [#67 - Refactor camera package](https://github.com/wurmf/OpenBooth/issues/67)
- [#46 - Burst mode](https://github.com/wurmf/OpenBooth/issues/46)
- [#7 - Camera settings](https://github.com/wurmf/OpenBooth/issues/7)
- [#45 - Logs in camera package](https://github.com/wurmf/OpenBooth/issues/45)
- [#43 - Include libgphoto2 library](https://github.com/wurmf/OpenBooth/issues/43)
- [#44 - Red Picture Bug](https://github.com/wurmf/OpenBooth/issues/44)

## KeyValueStore
The KeyValueStore is responsible for storing all persistent properties which are used in the application
- [#55 - Tests for KeyValueStore](https://github.com/wurmf/OpenBooth/issues/55)

## StorageHandler
The StorageHandler is responsible for managing all folders in the OpenBooth home directory
- [#56 - Test for StorageHandler](https://github.com/wurmf/OpenBooth/issues/56) 

## Triggering
The application could allow to trigger a shot in multiple ways: presentation dongle, smartphone, touchscreen, speech recognition, gestures, etc.
- [#58 - Triggering with presentation dongle](https://github.com/wurmf/OpenBooth/issues/58)

## Image Upload
All photos taken by the OpenBooth application should be uploaded to a webserver to allow remote access.
- [#59 - Image Upload](https://github.com/wurmf/OpenBooth/issues/59)

## Clean Wiki & Repository
- [#65 - Clean up wiki](https://github.com/wurmf/OpenBooth/issues/65) 

## Documentation
- [#62 - Documentation for software architecture](https://github.com/wurmf/OpenBooth/issues/64)


## Planned Features
- Filters
- Logo
- Greenscreen