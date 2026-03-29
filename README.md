# CertiChain

CertiChain is a blockchain-based certificate verification project built on Ethereum Sepolia. It helps prevent fake certificates by storing certificate hashes on-chain and allowing users to verify authenticity through a simple frontend interface.

## Problem It Solves

Fake or modified certificates are difficult to verify quickly. CertiChain solves this by recording certificate hashes on the blockchain, making verification secure, transparent, and tamper-resistant.

## What Has Been Built So Far

### Day 3: Smart Contract

The CertiChain smart contract was written, compiled, deployed, and tested on the Ethereum Sepolia testnet.

It supports:

- storing a certificate hash on-chain
- preventing duplicate certificate entries
- verifying whether a certificate exists
- returning the issuer address and timestamp

### Day 4: Basic dApp Interface

A simple frontend was created to make the project feel like a usable app instead of only a Remix contract demo.

The frontend includes:

- a basic homepage for CertiChain
- an app flow section explaining the user journey
- an Add Certificate section
- a Verify Certificate section
- MetaMask connection logic prepared in JavaScript

### Day 5: Applying Blockchain Concepts

One important blockchain idea applied today is that blockchain should store proof, not full files.

Instead of storing entire certificates on-chain, CertiChain now focuses on storing only a SHA-256 proof hash. This makes the project more realistic and aligns better with blockchain basics such as immutability, transparency, and efficient storage.

The frontend was improved by adding:

- a certificate file input
- local SHA-256 hash generation in the browser
- clearer explanation of why only hashes are stored on-chain
- a better project flow from file to proof to on-chain verification

The smart contract design was also upgraded in the codebase to introduce:

- an `owner` role
- authorized issuers
- issuer management through `authorizeIssuer()` and `revokeIssuer()`
- stronger real-world logic where not every wallet should be able to issue certificates

## Smart Contract Functions

### `addCertificate(string _certHash)`

Stores a certificate hash on the blockchain with:

- issuer wallet address
- timestamp
- issuer authorization checks

### `verifyCertificate(string _certHash)`

Checks whether the certificate exists and returns:

- validity status
- issuer address
- timestamp

### `authorizeIssuer(address _issuer)`

Allows the contract owner to grant certificate issuing permission to a trusted wallet.

### `revokeIssuer(address _issuer)`

Allows the contract owner to remove certificate issuing permission from a trusted wallet.

## Improved Project Flow

1. The user uploads a certificate file.
2. The browser generates a SHA-256 hash locally.
3. The generated hash is used in the **Add Certificate** section.
4. The smart contract runs `addCertificate()`.
5. Only the certificate hash is stored on-chain.
6. The same hash can later be checked in the **Verify Certificate** section.
7. The smart contract runs `verifyCertificate()`.
8. The UI shows whether the certificate is valid, along with issuer and timestamp details.

## Tech Stack

- Solidity
- Remix IDE
- Ethereum Sepolia Testnet
- MetaMask
- HTML
- CSS
- JavaScript
- ethers.js
- Web Crypto API

## Contract Details

- Network: Ethereum Sepolia
- Contract Address: `0x508219C5B697cc983ED8C1f536adEa69BB9025d9`

## Project Files

- `contract.sol` - Solidity smart contract
- `index.html` - main frontend interface
- `style.css` - frontend styling
- `app.js` - frontend logic, hash generation, and contract interaction code
- `README.md` - project documentation

## Current Status

- Smart contract deployed successfully on Sepolia
- Certificate add and verify flow tested in Remix
- Basic frontend created for user interaction
- File-based SHA-256 hash generation added to improve the real project flow
- Wallet integration logic added for future full dApp connection
- Improved contract version added in the repository with owner and authorized issuer logic

## How To Run The Frontend

1. Open `index.html` in a browser.
2. Make sure MetaMask is installed and unlocked.
3. Switch the wallet network to Sepolia.
4. Upload a file to generate its SHA-256 hash locally.
5. Use the generated hash to test the add and verify flow.

## Future Improvements

- Improve wallet compatibility across browsers
- Show transaction history and certificate records
- Build a React-based frontend
- Redeploy the upgraded contract and connect the new ABI to the frontend

## Author Note

This project was built as part of a blockchain learning challenge to move from understanding concepts to building a real smart contract and a basic dApp experience.
