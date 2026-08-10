why its native ?
because it runs natively in all plateforms 
like ios android easily no need to learn another language

it had safeAreaView
Because phones have notches
we dont want to cut our app because of camera
it provides

import { safeAreaView } from 'react-native-safe-area-context';

for scroll
scrollview vs flatlist


scrollview 
good for forms & short content
bad for long dynamic lists

flatlist
virtualized-recycle off screen items
build for dynamic lists and infinitet scroll


now we add nativewind
npm install nativewind react-native-reanimated react-native-safe-area-context
npm install --dev tailwindcss@^3.4.17 prettier-plugin-tailwindcss@^0.5.11 babel-preset-expo

than go on nativewind web site and follow basic setup steps

/** @type {import('tailwindcss').Config} */
module.exports = {
  // NOTE: Update this to include the paths to all files that contain Nativewind classes.
  content: ["./app/**/*.{js,jsx,ts,tsx}", "./components/**/*.{js,jsx,ts,tsx}"],
  presets: [require("nativewind/preset")],
  theme: {
    extend: {},
  },
  plugins: [],
};


than we give our app folder css like this
"./app/**/*.{js,jsx,ts,tsx}",

than for tab navigation go on expo documentation and search tabs

search = tabs

than you see 'native tabs'






when we start app we use clerk authentication 
we go on clerk and than do setup 
add dependencies

npx expo install @clerk/expo expo-secure-store

than add 

npx expo install expo-web-browser expo-auth-session

add expo public key in .env

clerk auth is only in sign-in and sign-up page

when we done doing authentication now we move forward to setup db on supabase

Greninja
@n!\^b()r$e

npm install @supabase/supabase-js

add env variable