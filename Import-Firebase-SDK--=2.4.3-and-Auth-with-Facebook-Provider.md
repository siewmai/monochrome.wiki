### 1. Create Firebase App
Register free account on [Firebase](https://www.firebase.com/)
Create your app on Dashboard and click on Manage App

### 2. Your Firebase App Base URL
Once your viewing your app, when **Data** is selected on left menu, the url in your browser location is your **Firebase APP Base URL**
For example, `https://mai-monochrome.firebaseio.com/`

### 3. Enable Facebook Authentication
Select **Login & Auth** on left menu, select **Facebook** on the provider tab
Check **Enable Facebook Authentication**
Provide your Facebook App ID and Facebook App Secret

### 4. Install Firebase SDK via CocoaPods
Add `pod 'Firebase', '>= 2.4.3'` to your Podfile and run `pod install` in terminal

### 5. Create DataService Skeleton
Create a DataService Skeleton

`import Foundation`  
`import Firebase`  
`class DataService {`  
    `static let instance = DataService()`  
    `private var _REF_BASE = Firebase(url: "\(YOUR_FIREBASE_URL)")`  
    `var REF_BASE: Firebase {`  
        `return _REF_BASE`  
    `}`  
`}`  

### 6. Auth with Facebook Provider
Once FBSDKLoginManager returned accessToken, authenticate Facebook user to your Firebase App by calling `authWithOAuthProvider` 
   
Here is the complete function

`@IBAction func connectWithFacebook(sender: AnyObject) {`
        
        let facebookLogin = FBSDKLoginManager()
        facebookLogin.logInWithReadPermissions(["email", "public_profile", "user_friends"], fromViewController: self) { facebookResult, facebookErr in
            if facebookErr != nil {
                print("Facebook login failed. Error \(facebookErr)")
            } else if facebookResult.isCancelled {
                print("Facebook login was cancelled.")
            } else {
                let accessToken = FBSDKAccessToken.currentAccessToken().tokenString
                print("Successfully logged in with facebook. \(accessToken)")
                DataService.instance.REF_BASE.authWithOAuthProvider("facebook", token: accessToken,
                    withCompletionBlock: { error, authData in
                        if error != nil {
                            print("Login failed. \(error)")
                        } else {
                            print("Logged in! \(authData)")
                        }
                })
            }
        }
   ` }`
