# Sadya Home: first plan

Status: a draft to discuss. Nothing here is decided until we answer the questions in section G.

We want one iPhone app that both of us can use to control the smart devices at home without thinking about it. Lights come first, and every light works with Philips Hue.

**The short version:** build our own app on top of Apple's smart home system (HomeKit). We would stop using Apple's Home app day to day, but keep the system behind it, because that is what HomePod voice control uses. Talk to the Hue Bridge directly only for things Apple's system can't do.

## A. What we want

| ID | Goal | How we'll know it works |
|---|---|---|
| A1 | Quick | The usual scene is one tap away, without opening the app |
| A2 | Easy to organize | Either of us can move, hide or rename something without looking up how |
| A3 | Good for two people | Both of us see the same rooms and scenes, and each can pick our own favorites |
| A4 | Works from the iPhone's own surfaces | Scenes and lights work from widgets, Control Center, the Lock Screen and the Action button |
| A5 | Works by voice | "Hey Siri" on a HomePod changes scenes |
| A6 | Room to grow | A new kind of device fits in without redesigning the app |

What we're getting away from: the Hue app is bloated, badly organized and full of ads. Apple's Home app is too bare, and is still clunky and hard to organize.

## B. What Apple and Philips Hue allow

Checked on December 27, 2026. "Confirmed" means read in the maker's own current documentation. The rest needs care.

| ID | Finding | How sure |
|---|---|---|
| B1 | An iPhone app with permission can read and change the rooms, accessories and scenes in Apple's system. Our app and Apple's Home app would show the same home. ([HomeKit](https://developer.apple.com/documentation/homekit)) | Confirmed |
| B2 | An app's controls can go in Control Center, on the Lock Screen and on the Action button. Each is a button or an on/off switch, so there is no brightness slider. ([Controls](https://developer.apple.com/documentation/widgetkit/creating-controls-to-perform-actions-across-the-system)) | Confirmed |
| B3 | Widgets can have buttons and switches, but they do nothing until the iPhone is unlocked. ([Widget buttons](https://developer.apple.com/documentation/widgetkit/adding-interactivity-to-widgets-and-live-activities)) | Confirmed |
| B4 | iOS limits how often a widget refreshes, typically 40 to 70 times a day. If someone uses a wall switch, a widget can show the old state for a while. ([Widget updates](https://developer.apple.com/documentation/widgetkit/keeping-a-widget-up-to-date)) | Confirmed |
| B5 | A HomePod can run scenes from Apple's system by name, such as "Set the good night scene". It also acts as the home hub, which lets us control things while away. ([HomePod guide](https://support.apple.com/guide/homepod/apd8085c1032), [home hubs](https://support.apple.com/en-us/102557)) | Confirmed |
| B6 | An app can add its own Siri phrases, called App Shortcuts, and a HomePod can run them if the app is on a companion iPhone or iPad. ([WWDC23 session](https://developer.apple.com/videos/play/wwdc2023/10102/)) | Apple said so in 2023; needs a test today |
| B7 | iOS 27.3 has a preview that lets Siri call an app's actions from ordinary speech. Turning it on makes the app's older Siri phrases unavailable to Siri. Apple lists iPhone, iPad, Mac and Vision Pro for it, and doesn't list HomePod. ([Siri tools](https://developer.apple.com/documentation/appintents/bringing-custom-actions-and-content-to-siri)) | Confirmed, but a preview that may change |
| B8 | The Hue Bridge accepts commands straight from an app on the same Wi-Fi, after someone presses the button on the Bridge once. It also reports changes as they happen. | Read in a copy of Hue's developer guide, not the original |
| B9 | Hue advises at most about 10 commands a second to single lights, and 1 a second to a room. A brightness slider has to send fewer updates than a finger makes. | Same copy of Hue's guide |
| B10 | Direct commands to the Bridge work only at home. Using Hue while away needs a Hue account, an app registered with Hue, and their cloud. | From other developers' guides |
| B11 | Hue scenes can be added to Apple's system one at a time, but the copies don't update when the Hue scene changes. ([Hueblog](https://hueblog.com/2025/10/01/apple-home-scene-export-via-matter-finally-possible/)) | Reported by Hueblog and one of its readers |
| B12 | One developer reported that changing HomeKit devices from a widget failed on iOS 18.4 unless the app itself did the work. Other apps already sell HomeKit widgets, so there seems to be a way. ([report](https://developer.apple.com/forums/thread/779354)) | Not verified; the first thing to test |

**What "replacing the Home app" can mean.** We can replace the app we look at and tap. We can't replace Apple's system behind it and keep built-in HomePod control. We would probably still open Apple's app now and then to set up a HomePod or invite someone to the home.

## C. Ways to build it

| ID | Approach | Good | Bad |
|---|---|---|---|
| C1 | Apple's system only | HomePod scenes, control while away and sharing between us already exist. Other brands work too. | Hue's moving scenes and effects may be out of reach. Depends on { B12 – widget reliability }. |
| C2 | Hue Bridge only | Everything Hue offers, with fast updates. | Lights only. HomePod voice needs a second route, control while away needs Hue's cloud, and other devices would each need their own work. |
| C3 | **Apple's system first, Hue added where it helps** (recommended) | Starts as simply as { C1 – Apple only }, and leaves room for Hue effects later. | The app must match up the same light in two systems once Hue is added. |
| C4 | Our own server at home | Most control, and works with devices Apple doesn't support. | Something to run and repair. If it stops, the lights stop answering the app. |

{ C3 – Apple first, Hue later } fits best because { A5 – voice } and { A6 – room to grow } come almost free with Apple's system. We'd add Hue only when we can name something we miss.

One rule either way: wall switches, HomePods and the existing apps must keep working if our app breaks.

## D. Ideas for the app

These are starting points to react to.

| ID | Idea | Why |
|---|---|---|
| D1 | Open on "now": the room you're using, its scenes, and one brightness control | Most visits are for one quick change |
| D2 | Scenes before single lights. Single lights are one level down. | We think "movie night", not "lamp 3 at 40%" |
| D3 | Shared rooms and scenes, personal favorites | Serves { A3 – two people } without two separate setups |
| D4 | Drag to arrange, and hide what you never touch | The main complaint about both current apps |
| D5 | One "All off" that is always in the same place | The most common thing to do when leaving or going to bed |
| D6 | Undo after a scene change | Makes it safe to try things when someone else is in the room |
| D7 | Scenes that follow the time of day, so one button does the right thing | Fewer buttons to choose from |
| D8 | Say plainly when a light doesn't answer, and which one | Silent failures are worse than slow ones |

Left out on purpose: ads, a shop, accounts, news, and a scene gallery to browse.

**Outside the app**

| ID | Surface | First version |
|---|---|---|
| D9 | Control Center, Lock Screen and Action button | One control you point at any scene, and an on/off switch for a room |
| D10 | Home Screen widget | Small: one room. Medium: four favorite scenes. |
| D11 | Brightness from a widget | Fixed steps, such as 10, 40 and 100%, because of { B2 – no sliders in controls } |

## E. Voice on HomePod

| ID | Route | What you say | Trade-off |
|---|---|---|---|
| E1 | **Scenes saved in Apple's system** (recommended) | "Hey Siri, movie night" | No voice code to write, and it doesn't depend on our app |
| E2 | Our own Siri phrases | "Hey Siri, movie night in Sadya Home" | Can do more, but the app's name must be in the phrase and an iPhone is involved |
| E3 | The new Siri preview | Ordinary speech | May change, and isn't listed for HomePod. It also switches off { E2 – our own phrases } in Siri. Wait. |

So when you make a scene in our app, it should be saved in Apple's system. That way it works by voice straight away.

## F. Order of work

| ID | Step | Done when |
|---|---|---|
| F1 | Agree on this plan | Section G is answered |
| F2 | Small test app on a real iPhone | We know whether the four tests below pass |
| F3 | Sketch the main screens | We both pick one direction |
| F4 | First usable version: rooms, scenes, brightness, All off | We both use it for a week in place of the old apps |
| F5 | Widgets and controls | The usual scene is one tap from the Lock Screen |
| F6 | Making and editing scenes | A new scene works by voice on a HomePod |
| F7 | Hue extras, then other devices | We have a list of what we miss |

**The tests in { F2 – small test app }**

These come first because the answers could change { C3 – Apple first, Hue later }.

| ID | Test | If it fails |
|---|---|---|
| F2.1 | Run a scene from a Control Center control and a widget with the app fully closed | Let the control reach the Hue Bridge itself, or let it open the app |
| F2.2 | Do the same away from home, through the home hub | Controls work only at home at first |
| F2.3 | Reach the Hue Bridge directly from a control, at home | Hue extras stay inside the app |
| F2.4 | Change a light at the wall and time how long the control and widget take to notice | Prefer scene buttons, which have no state to get wrong, over on/off switches |

## G. Questions for both of us

Answer with the ID and a letter, such as "G1 a, G2 b".

| ID | Question | Choices | Suggested |
|---|---|---|---|
| G1 | Is it fine to keep Apple's system in the background and replace only the app we use? | a) Yes  b) No, leave Apple's system completely | a |
| G2 | Which approach? | a) { C1 – Apple only }  b) { C2 – Hue only }  c) { C3 – Apple first, Hue later }  d) { C4 – own server } | c |
| G3 | Are all the lights already in Apple's Home app, with the rooms right? | a) Yes  b) Partly  c) No | Needs a look |
| G4 | Which Hue features would you miss? | a) None  b) Moving scenes and effects  c) Something else | Needs an answer from each of us |
| G5 | Which three things do you do most with the lights? | Open answer from each of us | This decides the first screen |
| G6 | What comes after lights? | Open answer | Nothing until { F4 – first version } is in daily use |
| G7 | Which devices should it run on? | a) iPhone only  b) iPhone and iPad  c) Also Apple Watch and Mac | a |
| G8 | Is "Sadya Home" the right name? It matters because it is spoken in { E2 – our own phrases }. | a) Yes  b) Something else | Open |

## H. Keeping this repository safe to share

This repository is public.

- H1. Never commit Bridge keys, Apple team ids, network addresses, serial numbers, or the real names of rooms and devices.
- H2. Use made-up homes in examples, tests and screenshots.
- H3. A Bridge key can control every light, so the app keeps it in the iPhone's Keychain.
