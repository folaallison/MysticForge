# MysticForge Token Contract 🔮

A Clarity smart contract implementing a fantasy-themed fungible token with a unique **Lunar Cycle Enchantment System** for the Stacks blockchain.

## Overview

MysticForge (MFRG) is an arcane essence token that incorporates time-based mechanics through a lunar cycle system. The contract features spell-casting cooldowns, enchanted vaults for token locking, and a ritual proposal system—all governed by the progression of lunar cycles.

## Token Details

- **Token Name:** MysticForge
- **Symbol:** MFRG
- **Max Supply:** 99,000,000,000 tokens
- **Type:** SIP-010 Fungible Token

## Core Features

### 1. Lunar Cycle System ☽

The contract operates on a lunar cycle mechanism that acts as a time-tracking system:

- **Current Cycle Tracking:** Maintains a `current-lunar-cycle` counter
- **Manual Advancement:** The Grand Wizard (contract deployer) can advance the lunar cycle
- **Time-Based Logic:** All time-dependent features reference the lunar cycle count

```clarity
(advance-lunar-cycle) ; Increments the lunar cycle by 1
(get-lunar-cycle)     ; Returns the current lunar cycle
```

### 2. Arcane Transfer with Spell Cooldown ⚡

Transfers are subject to a **10 lunar cycle cooldown** to prevent rapid successive transfers:

```clarity
(arcane-transfer <amount> <destination-principal>)
```

**Features:**
- Enforces 10-moon minimum between transfers from the same address
- Automatically updates the sender's last spell moon
- Returns `ERR-SPELL-RECHARGE` (u102) if cooldown not met

### 3. Enchanted Vault (Token Locking) 🔐

Users can seal tokens in an enchanted vault with a time-locked release:

```clarity
(seal-in-enchanted-vault <essence-amount> <seal-duration>)
(unseal-from-vault)
```

**Mechanics:**
- Locks tokens for a specified number of lunar cycles
- Calculates a `break-moon` (release time) based on current cycle + duration
- Tokens can only be unsealed after the break-moon is reached
- Automatically transfers tokens back to the original owner upon unsealing

**Error Codes:**
- `u111`: No vault found for the user
- `u112`: Break moon not yet reached (too early to unseal)

### 4. Arcane Ritual Proposal System 📜

A governance-like system where users can propose rituals (proposals):

```clarity
(propose-arcane-ritual <ritual-scroll> <preparation-period>)
(join-arcane-ritual <ritual-id>)
```

**Features:**
- Rituals have a preparation period measured in lunar cycles
- Each ritual has a `conjure-moon` (creation time) and `cast-moon` (deadline)
- Users can only join rituals before the cast-moon is reached
- Tracks believers, skeptics, and ritual status

**Error Codes:**
- `u113`: Ritual not found
- `u114`: Ritual deadline has passed (cast-moon reached)

## Contract Constants

```clarity
GRAND-WIZARD          ; Contract deployer (tx-sender at deployment)
ERR-WIZARD-ONLY       ; Error u100 - Wizard-only function
ERR-MANA-EXHAUSTED    ; Error u101 - Insufficient balance
ERR-SPELL-RECHARGE    ; Error u102 - Cooldown not met
```

## Data Structures

### Spell Cooldown Map
```clarity
{
  last-spell-moon: uint  ; Last lunar cycle when transfer occurred
}
```

### Enchanted Vault Map
```clarity
{
  essence-amount: uint,  ; Amount of tokens locked
  seal-moon: uint,       ; Lunar cycle when sealed
  break-moon: uint       ; Lunar cycle when unsealing is allowed
}
```

### Arcane Rituals Map
```clarity
{
  high-sorcerer: principal,        ; Ritual proposer
  ritual-scroll: string-utf8,      ; Ritual description
  believers: uint,                 ; Support count
  skeptics: uint,                  ; Opposition count
  is-active: bool,                 ; Ritual status
  conjure-moon: uint,              ; Creation lunar cycle
  cast-moon: uint                  ; Deadline lunar cycle
}
```

## Usage Examples

### Advancing Time
```clarity
;; Grand Wizard advances the lunar cycle
(contract-call? .mysticforge advance-lunar-cycle)
```

### Transferring Tokens
```clarity
;; Transfer 1000 tokens (subject to 10-moon cooldown)
(contract-call? .mysticforge arcane-transfer u1000 'SP2...)
```

### Locking Tokens
```clarity
;; Seal 5000 tokens for 20 lunar cycles
(contract-call? .mysticforge seal-in-enchanted-vault u5000 u20)

;; Later, after 20+ cycles have passed:
(contract-call? .mysticforge unseal-from-vault)
```

### Creating a Ritual
```clarity
;; Propose a ritual with 15-cycle preparation period
(contract-call? .mysticforge 
  propose-arcane-ritual 
  u"Summon the Digital Dragons" 
  u15
)
```

## Important Considerations

### ⚠️ Cooldown Interaction
The `seal-in-enchanted-vault` function calls `arcane-transfer` internally, which means:
- Sealing tokens will trigger the spell cooldown
- You must wait 10 lunar cycles before making another transfer
- This applies even if you're just moving tokens to the vault

### ⚠️ Lunar Cycle Dependency
All time-based features depend on the Grand Wizard manually advancing the lunar cycle:
- No automatic time progression
- The Grand Wizard must call `advance-lunar-cycle` for time to move forward
- This creates centralization around time management

### ⚠️ Vault Limitations
- Each address can only have one active vault at a time
- Creating a new vault overwrites the previous one (if unsealed)
- Tokens are held by the contract during the lock period

## Security Notes

1. **Centralized Time Control:** The Grand Wizard has exclusive control over lunar cycle advancement
2. **Cooldown Bypass:** The contract itself is not subject to transfer cooldowns when returning vault tokens
3. **No Emergency Exit:** Tokens locked in the vault cannot be retrieved until the break-moon, even by the Grand Wizard
4. **Ritual Vote Tracking:** The `join-arcane-ritual` function has incomplete logic (marked with "Additional ritual joining logic here")

## Development Status

**Incomplete Features:**
- The `join-arcane-ritual` function lacks vote recording logic
- No mechanism to execute or finalize rituals
- Token minting functions are not implemented
- No wizard-only administrative functions besides lunar cycle advancement

## License

This contract uses a fantasy-themed implementation for educational and creative purposes.

---

*"By the power of the blockchain, may your tokens be forever immutable and your vaults eternally secure."* ✨