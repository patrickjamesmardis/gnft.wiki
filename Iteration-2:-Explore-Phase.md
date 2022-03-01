## Iteration 2 Explore Phase Work Plan
- Create UI
- Token UI
- Dashboard UI
- View created tokens
- View owned tokens
- NFT Contract
- Market Contract
- P5 Sketch GUI Controls
- P5 Sketch Parser


## Iteration 2 Work Accomplished
This iteration was successful in implementing the features listed above. 

### Create UI
In this iteration, I moved forward with a block style editor and added sliders to control the variables inside a block. I was able to use ace's editor commands to allow for navigation between blocks, and I used babel's parser to parse the block's content and find any variable declarations. 

### Token UI
I updated the token page to include buttons to control the sell and purchase of a token. 

### Dashboard UI
I crated the creator dashboard page to allow users to view all of the tokens they have created. From this page, then can access the token's page to further control their created tokens.

### View created tokens
To accomodate viewing created tokens, I added an enumeration to the token contract that keeps track of the artist of a token. This allows the client side to access the total number of created tokens, then iterate over those tokens by index.

### View owned tokens
To accomodate querying by owner, I was able to use OpenZeppelin's ERC721 Enumerable interface to enumerate the owners of tokens.

### NFT Contract
I updated the NFT contract to inculde the following mappings, along with the appropriate functions to query and update these mappings. This provides the ability to query tokens by their creator.
- token id => artist
- artist => total created
- artist => (created index => token id)
- token id => created index

I also added the ability to burn a token if a user desires, and I plan on adding this feature to the client side in the next iteration.

This iteration's token contract is deployed to the following addresses:
- [Mumbai: 0x753158555293521703834aB587b408b36b2e8593](https://mumbai.polygonscan.com/address/0x753158555293521703834aB587b408b36b2e8593)
- [Polygon: 0xFE45483C912C8Fc82e5eBBED66011385c6d6cbac](https://polygonscan.com/address/0xFE45483C912C8Fc82e5eBBED66011385c6d6cbac)

### Market Contract
I updated the market contract to include the following mappings, along with the appropriate functions to query and update these mappings. This provides the ability to iterate over the unsold items in the market.
- unsold index => item id
- item id => unsold index

I also added a function to cancel the sell of an item.

This iteration's market contract is deployed to the following addresses:
- [Mumbai: 0x637fCEaa009cC83e63C5099EE005FE00df7EFD9A](https://mumbai.polygonscan.com/address/0x637fCEaa009cC83e63C5099EE005FE00df7EFD9A)
- [Polygon: 0x753158555293521703834aB587b408b36b2e8593](https://polygonscan.com/address/0x753158555293521703834aB587b408b36b2e8593)

## Deliverables
This iteration's app is deployed to both [mumbai.g-nft.app](https://mumbai.g-nft.app) and [polygon.g-nft.app](https://polygon.g-nft.app) to provide access to the app on both the Mumbai Testnet and the Polygon Mainnet. Some screen recordings of the app are below.

### Create GNFT
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i2/create.gif)

### Sell GNFT
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i2/sell.gif)

### Market + Purchase GNFT
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i2/market-purchase.gif)

### Cancel Sell
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i2/cancel-sell.gif)

### Creator Dashboard
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i2/creator-dashboard.gif)

### My GNFTs
![GNFT Screen Recording](https://github.com/patrickjamesmardis/gnft/blob/dev/process/i2/my-gnfts.gif)