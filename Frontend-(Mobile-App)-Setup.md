# Setup A React-Native Project
## Android Studio Installation
1. Just go to this site: https://developer.android.com/studio/index.html?hl=id and follow the instructions. :)

## Genymotion Installation
1. Download genymotion via https://www.genymotion.com/ then install it on your machine.
2. Run the genymotion and create a device simulator to your machine.

## Nodejs &  NPM Installation
1. Go to the site https://nodejs.org/en/download/, download the file that fit to your machine and install it.
2. You may need to add nodejs to your machine's environment variable.
3. Validate your nodejs installation via command line/terminal using these command below:  
`node -v`  
`npm -version`  

   If those two command above return the version of node and npm that you've installed then congratulations, you've installed your nodejs and npm correctly.

## Create Your React-Native Project
### Using React-Native Init
1. Make sure your machine is connected to the internet.
2. Install the React-Native cli (command line interface) using these command below:  
`npm install -g react-native-cli`  
3. Install yarn using npm command:  
`npm install -g yarn`
3. Make a folder for your workspace.
4. Navigate to your workspace and create a new react-native project by executing the command below:  
`react-native init antrean_mobile`  
5. Start your react-native server using `react-native start`. 
6. Then start the react-native app by executing:  
`react-native run-android` to run it on android  
`react-native run-ios` to run it on ios

### Using Create-React-Native-App
1. Make sure your machine is connected to the internet.
2. Install the React-Native cli (command line interface) using these command below:  
`npm install -g create-react-native-app`  
3. Make a folder for your workspace.
4. Navigate to your workspace and create a new react-native project by executing the command below:  
`create-react-native-app antrean_mobile`  
5. Start your react-native server using `yarn start`. 
6. Then start the react-native app by executing:  
`yarn run android` to run it on android  
`yarn run ios` to run it on ios

### Add React-Navigation, Redux, React-Redux and Axios Libraries
1. Make sure your machine is connected to the internet.
2. Open terminal and navigate to where your mobile app project is.
3. Run these command:  
`yarn add react-navigation`  
`yarn add redux`  
`yarn add react-redux`  
`yarn add axios`  
