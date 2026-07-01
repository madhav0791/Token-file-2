# Facebook Login Website - Setup Guide

## Step 1: Facebook App banao
1. https://developers.facebook.com pe jao aur login karo
2. "My Apps" → "Create App" → Type mein "Consumer" choose karo
3. App ka naam do aur create kar do

## Step 2: Facebook Login add karo
1. App Dashboard mein "Add Product" dhundo
2. "Facebook Login" ke saamne "Set Up" pe click karo
3. Platform mein "Web" choose karo

## Step 3: App ID copy karo
1. Left menu mein "Settings" → "Basic" pe jao
2. "App ID" copy kar lo
3. `index.html` file kholo aur jahan likha hai:
   ```
   appId: 'YOUR_APP_ID_YAHAN_DAALO'
   ```
   Wahan apna App ID paste kar do

## Step 4: Website domain add karo
1. Settings → Basic mein "App Domains" field mein apna GitHub Pages domain daalo
   (jaise: `yourusername.github.io`)
2. Left menu mein "Facebook Login" → "Settings"
3. "Valid OAuth Redirect URIs" mein apna website URL daalo

## Step 5: GitHub pe upload karo
1. Naya GitHub repository banao
2. `index.html` file upload karo
3. Repository Settings → "Pages" mein jao
4. Source mein "main" branch select karo aur Save karo
5. 2-3 minute mein tumhari website live ho jayegi:
   `https://yourusername.github.io/repo-name`

## Step 6: App ko Live mode mein daalo
- Jab tak app "Development" mode mein hai, sirf tum (aur jinhe tum test user add karoge) hi login kar paoge
- Baaki logon ke liye kaam karwane ke liye, Facebook App Review se guzarna padega (email, public_profile jaise permissions ke liye)
- App Dashboard ke top pe "Development" → "Live" toggle milega

## Note
- Ye setup Facebook ka official, legitimate login system use karta hai
- User ka password kabhi bhi tumhari website pe nahi aata — sirf Facebook ke apne page pe
- Token sirf usi user ka milega jo khud login karega, apni marzi se
