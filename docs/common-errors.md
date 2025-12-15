# Common Solana RPC Errors

- `AccountNotFound`: The account does not exist or is not initialized.  
- `InstructionError`: A specific instruction failed during execution.  
- `BlockhashNotFound`: The provided blockhash is too old or invalid.

## Debug Tips

- Always check logs for signature and slot context  
- Use `simulateTransaction` before sending real funds  
- Validate account ownership and data layout
