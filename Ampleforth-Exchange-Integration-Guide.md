For assistance, please reach out to us at dev-support@ampleforth.org

## Introduction
The Ampleforth AMPL token is a standard ERC-20 token deployed on Ethereum, with one unique piece of behavior: it has a `rebase` function that adjusts the total supply up or down. The size of this adjustment is calculated automatically. 

When a rebase changes the total supply, all user wallets holding AMPL tokens adjust up or down globally by the same scaling factor. This global balance update happens atomically for all wallets in a single transaction. Ultimately, this means that when an exchange's pooled wallet balance is adjusted, user balances need to be adjusted accordingly.

<p align="center">
<img src="https://frgs3.s3-us-west-1.amazonaws.com/images/integration.jpg" width="700"></img>
</p>

Each time a `rebase` executes succesfully, the function emits a log message that includes an updated `totalSupply` 

    event LogRebase(
      uint256 indexed epoch,
      uint256 totalSupply
    );

This new `totalSupply` value from the log output, can be used to safely update user balances on centralized exchanges.

1.1 Rebase Rules
