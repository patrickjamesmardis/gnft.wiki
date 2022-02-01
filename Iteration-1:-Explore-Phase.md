## Iteration 1 Explore Phase Work Plan
- Architecture Setup
- CI + DNS Setup
- Header + Side Rail UI
- Create UI
- Token UI
- NFT Contract
- Market Contract
- Wallet Connection
- Mint NFT

With these configurations, I was ready to work on the NFT and Market contracts. The NFT contract follows the standards set by ERC721 and defines the logic for minting and transferring a token.

## Iteration 1 Work Accomplished
This iteration was successful in implementing the features listed above. 

### Architecture Setup
I began this iteration by setting up a Next app and Hardhat development environment. I added Tailwind CSS for clsss name styling and IBM's carbon components for some react UI components. I also added hardhat's solidity-coverage and etherscan plugins for testing coverage and contract verification, along with Openzeppelin's library of contracts to inherit the ERC721 standard. Finally, I set up the projects IPFS and Polygon endpoints on Infura.

### CI + DNS Setup
I configured Vercel to auto deploy once I push to GitHub, and I setup the project's domain (Google Domains) to point to the Vercel deployment. The main branch is deployed to [g-nft.app](https://g-nft.app), while the dev branch is deployed to [alpha.g-nft.app](https://alpha.g-nft.app).

### NFT + Market Contracts
With the architecture setup, I was able to build the NFT and Market contracts. The NFT contract defines the logic for minting and transferring a token, while the market contract defines pricing and processes orders using the token's interface. I first deployed and tested the contracts locally, and later deployed the NFT contract to the Mumbai Testnet. I didn't deploy the Market contract in this iteration as none of the front end features require it. The NFT contract is on the Polygon Mumnbai Testnet at address [0x717bFEBf21DD44bB8Fe191747DE4d2d2522e15Ab]('https://mumbai.polygonscan.com/address/0x717bFEBf21DD44bB8Fe191747DE4d2d2522e15Ab'). 

### Wallet Connection
Since the connection to a user's wallet is used in many layers of this app, I used React's Context features to store and control the wallet connection in a way that can be accessed by children components. I used the ethers library to connect to the project's Infura endpoint and web3modal coupled with walletconnect to connect to a browser extension or mobile wallet. 

### App Shell
Using carbon components, I created the app's UI shell. This includes a side navigation for the four main pages: create, browse, my tokens, and creator dashboard. It also includes a button to connect to the user's wallet. I also added a simple coming soon page with images of tokens from my feasibility tests.
![GNFT App Shell and Coming Soon Page](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i1/screenshot-1.png)

### Create + Mint
The create page allows a user to edit a P5 sketch and mint the sketch as an NFT. I'm using the ace editor component to support editing the sketch's draw function. As the user updates the code, the function controlling the sketch is updated as well. The title and description are also editable components, so the user has full control of the metadata being stored with the NFT. The pause/play button toggles the sketch playback, and the mint button begins the minting process. The minting process begins by capturing the data inside the canvas element and saving it as an image on IPFS. Once the image is saved, its URL is added to the rest of the data and stored on IPFS. The URL for the metadata triggers the NFT contract's mint function which requires the user to sign the transaction in their wallet. After the transaction is signed and confirmed, the page is redirected to display the token's data. More features will be added in coming iterations as I work on the graphical sketch controls.
![GNFT Create Page](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i1/screenshot-2.png)

### Token View
The token page uses Next's dynamic routing to render the page using the token's ID. This page retrieves the token's metadata URL from the NFT contract and then displays the data that is stored on IPFS. More features will be added in coming iterations as I work on adding the market functionality.
![GNFT Token Page](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i1/screenshot-3.png)

## Deliverables
This iteration's app is deployed to [alpha.g-nft.app](https://alpha.g-nft.app). Some gifs of app are below.

![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i1/process-1.gif)
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i1/process-2.gif)
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i1/process-3.gif)
