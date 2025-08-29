# Yield Basis contest details

- Join [Sherlock Discord](https://discord.gg/MABEWyASkp)
- Submit findings using the **Issues** page in your private contest repo (label issues as **Medium** or **High**)
- [Read for more details](https://docs.sherlock.xyz/audits/watsons)

# Q&A

### Q: On what chains are the smart contracts going to be deployed?
Ethereum Mainnet
___

### Q: If you are integrating tokens, are you allowing only whitelisted tokens to work with the codebase or any complying with the standard? Are they assumed to have certain properties, e.g. be non-reentrant? Are there any types of [weird tokens](https://github.com/d-xo/weird-erc20) you want to integrate?
The contract is supposed to work with standard ERC20 tokens and non-standard ERC20 Bitcoin wrappers, which will be paired with crvUSD.

___

### Q: Are there any limitations on values set by admins (or other roles) in the codebase, including restrictions on array lengths?
Owner is the DAO (trusted, has a delay due to voting time).
___

### Q: Are there any limitations on values set by admins (or other roles) in protocols you integrate with, including restrictions on array lengths?
No
___

### Q: Is the codebase expected to comply with any specific EIPs?
Gauge is expected to comply with ERC4626
___

### Q: Are there any off-chain mechanisms involved in the protocol (e.g., keeper bots, arbitrage bots, etc.)? We assume these mechanisms will not misbehave, delay, or go offline unless otherwise specified.
Off-chain mechanism is arbitrage (e.g. unrestricted)
___

### Q: What properties/invariants do you want to hold even if breaking them has a low/unknown impact?
https://github.com/yield-basis/yb-paper/blob/master/leveraged-liquidity-paper.pdf

Eq. 14 is the invariant which is constant when price oracle is constant:

(x0 - d)*y = const
___

### Q: Please provide links to previous audits (if any) and all the known issues or acceptable risks.
Link to previous audits: https://docs.yieldbasis.com/user/audits-bug-bounties
___

### Q: Please list any relevant protocol resources.
Whitepaper: https://github.com/yield-basis/yb-paper/blob/master/leveraged-liquidity-paper.pdf
Docs: https://docs.yieldbasis.com/user/how-it-works
___

### Q: Additional audit information.
Most important are AMM.vy and LT.vy, as well as dao/LiquidityGauge.vy as they can be blocking funds if there's an error. Otherwise, all .vy files (excluding LT-Restricted.vy) in contracts/ and contracts/dao

For testing the codebase, you need to install Poetry, run the following commands:
`curl -sSL https://install.python-poetry.org | python3 -`
or `brew install poetry` (if on mac with homebrew)
`poetry install`
`poetry run pytest`

Additionally, you can install pypy instead of python (virtual env with it)
Run this instead, `poetry run pytest -n <number of cores> --forked`
The number of cores of each person's machine that  want to engage will speed this up significantly



# Audit scope

[yb-core @ f042d1acddd7ad47b9c9ec0c2f8d804b5243d212](https://github.com/yield-basis/yb-core/tree/f042d1acddd7ad47b9c9ec0c2f8d804b5243d212)
- [yb-core/contracts/AMM.vy](yb-core/contracts/AMM.vy)
- [yb-core/contracts/CryptopoolLPOracle.vy](yb-core/contracts/CryptopoolLPOracle.vy)
- [yb-core/contracts/dao/CliffEscrow.vy](yb-core/contracts/dao/CliffEscrow.vy)
- [yb-core/contracts/dao/erc4626.vy](yb-core/contracts/dao/erc4626.vy)
- [yb-core/contracts/dao/GaugeController.vy](yb-core/contracts/dao/GaugeController.vy)
- [yb-core/contracts/dao/InflationaryVest.vy](yb-core/contracts/dao/InflationaryVest.vy)
- [yb-core/contracts/dao/interfaces/IVotes.vyi](yb-core/contracts/dao/interfaces/IVotes.vyi)
- [yb-core/contracts/dao/LiquidityGauge.vy](yb-core/contracts/dao/LiquidityGauge.vy)
- [yb-core/contracts/dao/StakeZap.vy](yb-core/contracts/dao/StakeZap.vy)
- [yb-core/contracts/dao/VestingEscrow.vy](yb-core/contracts/dao/VestingEscrow.vy)
- [yb-core/contracts/dao/VotingEscrow.vy](yb-core/contracts/dao/VotingEscrow.vy)
- [yb-core/contracts/dao/VotingPowerCondition.vy](yb-core/contracts/dao/VotingPowerCondition.vy)
- [yb-core/contracts/dao/YB.vy](yb-core/contracts/dao/YB.vy)
- [yb-core/contracts/Factory.vy](yb-core/contracts/Factory.vy)
- [yb-core/contracts/LT.vy](yb-core/contracts/LT.vy)
- [yb-core/contracts/VirtualPool.vy](yb-core/contracts/VirtualPool.vy)


