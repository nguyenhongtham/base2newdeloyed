# base2newdeloyed// SPDX-License-Identifier: MIT
import { ethers } from "hardhat";

async function main() {
  const [deployer] = await ethers.getSigners();
  console.log("Deploying contracts with account:", deployer.address);

  const initialSupply = ethers.parseUnits("1000000", 18); // 1 triệu token

  const MyToken = await ethers.getContractFactory("MyToken");
  const token = await MyToken.deploy(
    "HongTham Token",      // name
    "HTM",                 // symbol
    initialSupply
  );

  await token.waitForDeployment();

  const address = await token.getAddress();
  console.log("MyToken deployed to →", address);

  // Optional: verify trên Basescan
  // npx hardhat verify --network base <address> "HongTham Token" "HTM" <initialSupply>
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
