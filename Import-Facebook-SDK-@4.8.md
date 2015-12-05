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
Once your facebook app is created, on your App Dashboard, goto menu **Settings** and tab **Basic**, Add Platform for IOS and make following changes
* Specify your contact email (in order to make the app public)
* Provide your Bundle Identifier in the Bundle ID field
* Enable Single Sign On and click Save

Go to menu **Status/Review** and tab **Status**
In the first column 

_Do you want to make this app and all its live features available to the general public?_
Click on **Yes** to make it public

### 3. Configure the .plist for your project
Open your **.xcworkspace** project instead of original **.xcodeproj**
Right-click your **.plist** file and choose **Open As Source Code**
In the body of `<dict>...</dict>`  
**First**  
`<key>CFBundleURLTypes</key>`  
`<array>`  
  `<dict>`  
    `<key>CFBundleURLSchemes</key>`  
    `<array>`  
      `<string>fb[Your Facebook App ID]</string>`  
    `</array>`  
  `</dict>`  
`</array>`  
`<key>FacebookAppID</key>`  
`<string>[Your Facebook App ID]</string>`  
`<key>FacebookDisplayName</key>`  
`<string>Monochrome</string>`
 
**Second**  
`<key>NSAppTransportSecurity</key>`  
`<dict>`  
  `<key>NSExceptionDomains</key>`  
  `<dict>`  
    `<key>facebook.com</key>`  
    `<dict>`  
      `<key>NSIncludesSubdomains</key> <true/>`     
      `<key>NSThirdPartyExceptionRequiresForwardSecrecy</key> <false/>`  
    `</dict>`  
    `<key>fbcdn.net</key>`  
    `<dict>`  
      `<key>NSIncludesSubdomains</key> <true/>`  
      `<key>NSThirdPartyExceptionRequiresForwardSecrecy</key>  <false/>`  
    `</dict>`  
    `<key>akamaihd.net</key>`  
    `<dict>`  
      `<key>NSIncludesSubdomains</key> <true/>`  
      `<key>NSThirdPartyExceptionRequiresForwardSecrecy</key> <false/>`  
    `</dict>`  
  `</dict>`  
`</dict>`  

**Third**  
 `<key>LSApplicationQueriesSchemes</key>`  
    `<array>`  
        `<string>fbapi</string>`  
        `<string>fb-messenger-api</string>`  
        `<string>fbauth2</string>`  
        `<string>fbshareextension</string>`  
    `</array>`      


### 4. Connect Application Delegate
In your AppDelegate file, you must handle redirects from Facebook to your application:

`import FBSDKCoreKit`  
`import FBSDKLoginKit`  
`class AppDelegate : UIResponder, UIApplicationDelegate {`

    // ...

    func application(application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {

        return FBSDKApplicationDelegate.sharedInstance()
            .application(application, didFinishLaunchingWithOptions: launchOptions)
    }


    func applicationDidBecomeActive(application: UIApplication) {
        FBSDKAppEvents.activateApp()
    }

    func application(application: UIApplication, openURL url: NSURL,
        sourceApplication: String?, annotation: AnyObject?) -> Bool {

        return FBSDKApplicationDelegate.sharedInstance()
            .application(application, openURL: url,
                sourceApplication: sourceApplication, annotation: annotation)
    }
`}`

### 5. Connect with Facebook
In your View Controller, import `FBSDKCoreKit` and `FBSDKLoginKit`   
Copy and paste the following IBAction

`@IBAction func connectWithFacebook(sender: AnyObject) {`
        
        let facebookLogin = FBSDKLoginManager()
        facebookLogin.logInWithReadPermissions(["email", "public_profile", "user_friends"], fromViewController: self) { facebookResult, facebookErr in
            if facebookErr != nil {
                print("Facebook login failed. Error \(facebookErr)")
            } else if facebookResult.isCancelled {
                print("acebook login was cancelled.")
            } else {
                let accessToken = FBSDKAccessToken.currentAccessToken().tokenString
                print("Successfully logged in with facebook. \(accessToken)")
            }
        }
    }

Connect your Login UIButton to the IBAction and run the simulator to test the connection. You will see the returned `accessToken` on the debug window. 