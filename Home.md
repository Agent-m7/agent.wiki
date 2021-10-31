# Obey the Money God 🗿 earn FLX for your hardwork

Let’s go over two different scenarios, a simple one and a more complex one, where you can earn yield on your DeFi governance tokens or on your pegged stables such as USDC in case you are not keeping your stable allocation in RAI.

## A. Simple option: put your useless governance tokens to work

Do you have some of those valueless governance tokens in your wallet that are sitting idle? Let’s earn some yield on those.

TLDR, we will be doing the below actions, you can read through if you need further explanation.

* Lend your DeFi governance tokens on Fuse
* Borrow RAI on Fuse
* Lend RAI on Idle

Let’s start.

1. Go to Pool 64 on Rari’s Fuse (https://app.rari.capital/fuse/pool/64), connect your wallet and deposit all the valueless governance tokens you have in there. You will need to enable each one of them as collateral so you can borrow a higher amount against them.

Below screenshot shows all the tokens you can deposit as collateral. 

![](https://raw.githubusercontent.com/Agent-m7/agent/main/asset-list.jpg)

2. Now go to the borrow side in Pool 64 and borrow RAI, I recommend not exceeding 50-60% of your borrow limit as these governance tokens can quickly dump in market crashes, which would liquidate your position.

![](https://raw.githubusercontent.com/Agent-m7/agent/main/bbb.jpg)

3. Let’s now go to Idle Finance’s dashboard (https://idle.finance/#/dashboard/best). Idle Finance is a yield aggregator and the current RAI strategy basically rebalances the deposited RAI between AAVE and Fuse.  It has been live for a while with no incidents and was audited by Quantstamp. You can see that the current deposit APY for RAI is %3.9. On top of this, you get IDLE rewards as well as FLX rewards.

Click deposit, connect your wallet and deposit your RAI. 

![](https://raw.githubusercontent.com/Agent-m7/agent/main/idle.jpg)

**Here is a summary of the yields you will be earning:**

**Deposit & borrow rates on Fuse:** As of writing, there is no liquidity in this pool, so rates will move as you deposit and borrow. I estimate about 3%-5% net borrowing cost.

**Deposit rate on Idle:** 3.9% lending rate + 4~% Idle rewards + 14~% FLX rewards

**Overall:** Assuming you will use 50-60% of your borrowing power on Fuse, that’s on average 35-40% of your total DeFi token capital, so the net APY comes down to 6-7% of your capital. This is very attractive for your useless governance tokens considering you get 0.22% for UNI tokens on Compound.
You can sell the earned FLX rewards (tip: don’t, Vitalik also holds FLX), or stake them in the Uni V2 ETH/FLX pool for an additional 40% on the farmed FLX rewards.

## B. Complex option: earn 20%-25% APR on your USDC

TLDR, we will be doing the below actions, you can read through if you need further explanation.

* Lend USDC on AAVE (get 31% deposit interest + 1.81% AAVE rewards)
* Borrow RAI on AAVE (pay 3.28% borrow interest + get 8% FLX rewards)
* Supply the borrowed RAI on Fuse (get 1.3% deposit interest)
* Borrow ETH from Fuse (expected borrow cost 2-5%)
* Mint RAI on Reflexer using your borrowed ETH, take the minted RAI to LP on Uni V3 RAI/DAI pool (earn 25-40% FLX rewards + trading fees)

The rates here are very variable, both with regards to lending/borrowing rates, how tight you prefer to be with your liquidation ratios and how active you will be with managing your Uni V3 position.

Let’s start.

1. Go to https://app.aave.com/#/markets , connect your wallet, deposit your USDC and enable it as collateral.
 
2. Now borrow RAI on AAVE against your USDC collateral. Since both your collateral and your debt will be stable, you can use a relatively higher portion of your borrowing power compared to scenario A above. I personally use around 90% of my borrowing power when borrowing RAI against USDC, this is up to each individual’s risk tolerance.
 
At this point, you will be earning lending interest, stkAAVE rewards (both for lending and borrowing) as well as FLX rewards for borrowing RAI.

3. Let’s now go to Pool 46 on Fuse https://app.rari.capital/fuse/pool/46 , connect your wallet and deposit all the RAI you borrowed on AAVE, earning a small lending revenue.

4. Now borrow ETH on Fuse, as of writing there is no ETH borrowed, I estimate 2%-4% borrowing cost. We will assume 70% borrowing power is used.

5. Go to https://app.reflexer.finance/ , connect your wallet and create a new safe. Note that you don’t need to create a new one if you already have a MakerDAO or a Balancer proxy, which saves on gas cost.

Click Manage Safe, then choose Deposit & Borrow, deposit all the borrowed ETH (of course spare some ETH to use for gas) and borrow a RAI amount that suits your risk tolerance. I personally use 200%-225% c-ratio, the min c-ratio is 135%.

![](https://raw.githubusercontent.com/Agent-m7/agent/main/mint.jpg)

_Note: You can also mint RAI using DefiSaver and may be eligible to receive an airdrop if/when they announce a token._

Now go to the Uniswap V3 RAI/DAI pool, https://app.uniswap.org/#/add/0x03ab458634910aad20ef5f1c8ee96f1d6ac54919 and deposit your borrowed RAI into the RAI/DAI pool in equal amounts. You will now start earning FLX rewards as long as your range covers both the RAI market price and the RAI redemption price, if one falls outside of the range, you will not earn FLX rewards.

![](https://raw.githubusercontent.com/Agent-m7/agent/main/univ3.jpg)

**Here is a summary of the yields you will be earning:**

**Deposit & borrow rates on AAVE:** As of writing, there is a temporarily high USDC lending rate at 20%. Let’s assume a more realistic 7%. On top of this you will earn 1.75% stkAAVE rewards.

Your RAI borrowing cost is 3.28% with stkAAVE rewards of 3.47%, effectively 0% RAI borrow cost.

RAI borrowers on AAVE get their share of 10 FLX/per day, which is 4.0-4.5% APR.

**Deposit & borrow rates on Fuse Pool 46:** 1.3% RAI lending rate & 3% estimated ETH borrow cost

**RAI mint + LP on Uni RAI/DAI:** Using 200% collateral ratio to mint RAI against your ETH, you can earn 30%~ APR using the recommended Uni V3 price range that requires less rebalancing, or you can earn 55%~ APR using the optimal Uni V3 price range that requires active management. See more here https://docs.reflexer.finance/incentives/rai-uniswap-v3-mint-+-lp-incentives-program 

You also earn trading fees however these are too small to consider for now.

**Overall:** You will earn around 20-25% APR on your USDC depending on the variable rates and the price of the farmed FLX.
You can later on sell the earned FLX rewards (tip: don’t, Vitalik also holds FLX), or stake them in the Uni V2 ETH/FLX pool for an additional 40% on the farmed FLX. 


## Conclusion

Besides earning yield on your capital, you also contribute to the adoption of RAI. Do we still want to use USD-pegged stables in this $2.5 Trillion asset class that we collectively created, or do we want to have a new unit of account that is not pegged to the fiats? 

If you are not familiar with RAI, join the Discord channel to hang out and learn more. https://discord.gg/Bvq4vhMw 
