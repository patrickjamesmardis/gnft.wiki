## Iteration 3 Explore Phase Work Plan
- Create UI
- Token UI
- Dashboard UI
- View created tokens
- View owned tokens
- Wallet Connection
- P5 Sketch GUI Controls
- P5 Sketch Parser


## Iteration 2 Work Accomplished
This iteration was successful in implementing the features listed above. 

### Create UI
In this iteration, I added the functionality to create a block for all of the p5 shapes along with a color picker for the background color.

### Token UI
I update the token page to link to the profile of the user who created and/or owns the token.

### Profiles
I implemented a Firebase Firestore Database to store the username of an address, and I used Firebase Cloud Functions to create an API to read and update these usernames.

### Wallet Connection
I received some feedback that the UX of creating a wallet and authenticating can be pretty clunky, so I found a custodial wallet solution, magic.link. This allows users to create a wallet using just thier phone number without needing to manage their private keys.

### Dashboard UI, View created tokens, View owned tokens

I combined the views of created and owned tokens into a single wallet page. This page also allows users to create/edit/share their profile and transfer assets to other users.

## Deliverables
This iteration's app is deployed to both [g-nft.app](https://g-nft.app). The contracts are deployed at the following addresses on the Mumbai network:
- Market Contract: [0xE64E2Bc6693c5dC2c1b88302973346497A731cE0](https://mumbai.polygonscan.com/address/0xE64E2Bc6693c5dC2c1b88302973346497A731cE0)
- Token Contract: [0x8E4c5943A78766c436dc7A7d97f1f80f660Ac280](https://mumbai.polygonscan.com/address/0x8E4c5943A78766c436dc7A7d97f1f80f660Ac280)

Some screen recordings of the app are below.

### New Auth Flow (Magic)
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/main/process/i3/updated_auth_flow.gif)

### Create GNFT (Shapes)
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/main/process/i3/shapes.gif)

### Create GNFT (BG Color)
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/main/process/i3/bg-color.gif)

### Wallet Page (Transfer)
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/main/process/i3/transfer.gif)

### Profile Page
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/main/process/i3/view_user.gif)
