### Getting Started

Initially, when we first conceived the idea to create a health tracking app, we assumed there would be a simple API from Apple to connect with to fetch all the necessary data. Unfortunately for us, Apple uses its own programming language, Swift, while we were planning to build our in Javascript with React Native. 

Fortunately, we did not have to speed learn Swift in two weeks; there existed a library to remedy this very issue: React Native Health (https://github.com/agencyenterprise/react-native-health).

***
 

### Set up 

React Native Health list how to set up with an expo based app in their docs. However, as students only versed in JS and not Swift or apps in general, it was a little confusing at first what we were installing and what the commands we were using were doing. For other students and beginners interested in connecting to the Healthkit or any other SDK, I offer some tips. 

1. Have a React Native app set up already (we used the Expo CLI Quickstart from RN: https://reactnative.dev/docs/environment-setup)
2. In order to work in React Native, you will need an iOS folder in your project directory. This is where the dependencies for the app will live (similar to your `package.json` in some sense) but specifically for apps. To build this folder, you could work directly in xcode, but expo offers a simple solution to build them for you. Running `expo prebuild` will build the iOS and Android folders for you. 
3. Any time you update your dependencies or update the `app.json` file (like here: https://github.com/agencyenterprise/react-native-health/blob/master/docs/Expo.md), you will want to `cd ios` and run `pod install` (akin to `npm install`) to update the pods for your app. *_For uninstalling pods, running `pod install` will also uninstall, despite the command name._

### Fetching from Healthkit

Once the read/write permissions have been set up for Healthkit, you are ready to start fetching data! In our project, we made a custom context provider for our components, and then defined custom hooks for each fetch from Apple Healthkit. 

```Javascript
//custom context provider

export const HealthKitProvider = ({ children }) => {
  const [isLoaded, setIsLoaded] = useState(false);

  useEffect(() => {
    AppleHealthKit.initHealthKit(permissions, (error) => {
      if (error) {
        console.log('[ERROR] Cannot grant permissions!');
      }
      setIsLoaded(true);
    });
  }, []);

  return (
    <HealthkitContext.Provider value={{ isLoaded, AppleHealthKit }}>
      {children}
    </HealthkitContext.Provider>
  );
};
```
A simple custom hook:

```Javascript
export const useHealthkit = () => {
  return useContext(HealthkitContext);
};

export const useDailyStepCount = (date) => {
  const { isLoaded, AppleHealthKit } = useHealthkit();
  const [steps, setSteps] = useState(0);

  useEffect(() => {
    const options = {
      date: date,
    };
    if (isLoaded) {
      AppleHealthKit.getStepCount(options, (err, results) => {
        if (err) {
          return;
        }
        setSteps(results.value);
      });
    }
  }, [AppleHealthKit, isLoaded, date]);
  return steps;
};
```
### Final Notes

There are some limitations in building this way. Firstly, we were not able to test on an actual device, not without signing up for an Apple Developer account. We were not able to build an app up to production levels, so this is not a complete set up for an app, but, the xcode simulator offers a robust enough testing environment. This was purely an intellectual exercise for us, to see how much we could learn and build in our final weeks of the bootcamp.


