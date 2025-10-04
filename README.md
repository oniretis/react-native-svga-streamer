# react-native-svga-streamer

react-native-svga-streamerA cross-platform React Native library (Expo-compatible via config plugin / EAS) that streams SVGA animations and plays them immediately without fully downloading the SVGA file first. Designed for both bare React Native and Expo (managed) using create-react-native-library as a starter.This doc contains:Project scaffold + create-react-native-library commandsNative iOS (Objective-C++ / Swift) streaming player bridgeNative Android (Kotlin / Java) streaming player bridge using ExoPlayerTypeScript JS wrapper + eventsExpo Config Plugin notes for managed appsExample usage

## Installation


```sh
npm install react-native-svga-streamer
```


## Usage


```js
import { multiply } from 'react-native-svga-streamer';

// ...

const result = await multiply(3, 7);
```


## Contributing

- [Development workflow](CONTRIBUTING.md#development-workflow)
- [Sending a pull request](CONTRIBUTING.md#sending-a-pull-request)
- [Code of conduct](CODE_OF_CONDUCT.md)

## License

MIT

---

Made with [create-react-native-library](https://github.com/callstack/react-native-builder-bob)
