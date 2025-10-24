// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyBaseToken is ERC20 {
 constructor (uint256 initialSupply) ERC20 ("My Base Token", "MBT") {
 _mint (msg.sender, initialSupply * (10 ** decimals ()));
 }
}


English

Create a new file →→ Memetokane. Paste Sol Me Apar's code

3.

Compiler Tab → Version 0.8.20 Select Carke Compilation Caro

4. "" Deploy and run transactions™ tab me:

Environment: Injected Provider - Metamask

Contract: Memetokane

Initial Supply (e.g. 1000000000)

Deploy → Metamask confirms Deploy Bad BaseScan equivalent contract address open Karo of the phone

6. Go to "Verify and Publish Select Compiler Verston an Copied to clipboard.eatton

Copy
