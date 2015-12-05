### 1. Download the SDK via Pod
If your are new to CocoaPods, visit their [getting started documentation](https://guides.cocoapods.org/using/getting-started.html)

In terminal and working project directory, type `pod init` to generate pod file
Open the pod file with your favourite text editor, add 'FBSDKCoreKit', 'FBSDKLoginKit', and 'FBSDKShareKit' pods

`source 'https://github.com/CocoaPods/Specs.git'`
`# Uncomment this line to define a global platform for your project`
`platform :ios, ‘9.0’`
`# Uncomment this line if you're using Swift`
`use_frameworks!`

`target 'monochrome' do`
`pod 'FBSDKCoreKit'`
`pod 'FBSDKLoginKit'`
`pod 'FBSDKShareKit'`
`end`

Close your xcode working project and run pod install in terminal