### 1. Download the SDK via CocoaPods
If your are new to CocoaPods, visit their [getting started documentation](https://guides.cocoapods.org/using/getting-started.html)

In terminal and working project directory, type `pod init` to generate pod file
Open the pod file with your favourite text editor, add 'FBSDKCoreKit', 'FBSDKLoginKit', and 'FBSDKShareKit' pods

`source 'https://github.com/CocoaPods/Specs.git'`

`platform :ios, ‘9.0’`

`use_frameworks!`

`target 'monochrome' do`

`pod 'FBSDKCoreKit'`

`pod 'FBSDKLoginKit'`

`pod 'FBSDKShareKit'`

`end`


Close your xcode working project and run `pod install` in terminal

### 2. Create Facebook App and configure setting for IOS
Once your facebook app is created, on your App Dashboard, select Setings/Basic, Add Platform for IOS and make following changes
* Provide your Bundle Identifier in the Bundle ID field
* Enable Single Sign On and click Save