# Guild Vault
The Guild Vault belongs to Finance guilds. It holds valuable items that members deposit through guild missions, and it pays every member a weekly token dividend based on what it's worth. Open it from your guild's Community tab.

## Filling the vault
- The vault fills **only** through Finance guild deposit missions. There is no manual deposit button. See [Finance guild missions](Guild-Missions-and-Upgrades#finance-guild-missions).
- A deposit only takes as many items as the mission still needs.
- Each item type has a cap, set by the Vault Capacity upgrade: 500 at level 0, up to 1,000,000 at level 10.

## What items are worth
Every vault item has a token value. For most items it's the item's coin sell value divided by 10.

| Item | Token value |
|---|---|
| Gold (gem) | 5 |
| Polished Blue Stone | 75 |
| Polished Pink Stone | 75 |
| Polished Violet Stone | 100 |
| Polished Black Pearl | 150 |
| Polished Emerald | 200 |
| Polished Ruby | 300 |
| Polished Diamond | 500 |
| Gold Ingot | 2,500 |
| Gold Ring | 25,000 |
| Blue Stone Necklace | 40,000 |
| Pink Stone Necklace | 40,000 |
| Diamond Ring | 50,000 |
| Violet Stone Ring | 60,000 |
| Black Pearl Necklace | 90,000 |
| WonderStone | 100,000 |
| Emerald Necklace | 140,000 |
| Ruby Ring | 250,000 |

**Vault value** = the sum of quantity × token value for every item in the vault.

## Weekly dividend
The vault pays out every **Monday at 00:00 UTC**. The vault screen shows each step of the math.

1. **Vault value:** add up quantity × token value for each item.
2. **Pool:** vault value × weekly rate. The rate is 0.25% plus 0.05% per Vault Yield level, up to 0.75% at level 10.
3. **Your cut:** pool × your share of deposit weight.

### Deposit weight
- Your weight is the total token value of everything you've ever deposited into the vault through missions.
- Your share = your weight ÷ the total weight of all members who can be paid this week.
- Weight never goes down when the leader sells vault items. It resets only if the guild itself is sold.
- Members on join cooldown are skipped that week, and their weight doesn't count toward the total.

### Worked example
A guild has 50 Polished Emeralds and 2 Ruby Rings in the vault, and Vault Yield level 2.

1. Vault value: 50 × 200 + 2 × 250,000 = 510,000 tokens.
2. Weekly rate: 0.25% + 0.05% × 2 = 0.35%. Pool: 510,000 × 0.35% = 1,785 tokens.
3. You deposited the emeralds (weight 10,000). A guildmate deposited the rings (weight 500,000). Your share is 10,000 ÷ 510,000 ≈ 2.0%, so you get about 35 tokens, and your guildmate gets about 1,750.

Payouts are rounded down to whole tokens.

## Selling vault items
Only the **leader** can sell vault items. They're listed in the [Guild Store](Guild-Store).
- The price starts at the item's token value. The leader can run a sale down to 50%, in 10% steps.
- Listed items leave the vault, so they stop counting toward its value.
- Sale money goes to the **guild bank**, not to members directly.
- If the leader cancels a listing, unsold items go back into the vault.

## Linked guilds
Linking with a Finance guild does **not** give access to its vault or dividends. Linked guilds only receive a share of its Bank Rate and Clam Dividend bonuses. See [Linked guilds](Guilds#linked-guilds).

## See also
- [Guilds](Guilds)
- [Guild Missions and Upgrades](Guild-Missions-and-Upgrades)
- [Guild Store](Guild-Store)
- [Bank Investments](Bank-Investments)
- [Clam Market](Clam-Market)
- [Currencies](Currencies)
