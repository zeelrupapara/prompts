# Create Complete Platform Map

## Purpose
Create a comprehensive map of EVERY panel, feature, and user role to ensure nothing is missed.

## When to Use
- Day 5-6 of planning phase
- After requirements are documented
- Before starting architecture design

## Prompt Template

```
Based on docs/REQUIREMENTS.md and research on [PLATFORM_TYPE] platforms,
create a complete PLATFORM_MAP document that includes:

1. User Roles & Access Matrix
   - All user types (guest, registered, admin, etc.)
   - Permissions for each role
   - Hierarchy if applicable

2. All Panels/Sections Required
   - Public website sections
   - User platform sections
   - Admin platform sections
   - Any other specialized dashboards

3. Complete Feature Breakdown
   For each panel, list EVERY feature including:
   - Core functionality
   - Supporting features
   - Admin features
   - Settings/configuration
   - Reports/analytics

4. User Journeys
   - Critical paths through the platform
   - Feature dependencies
   - Integration points

Organize hierarchically so I can:
- Check off features as implemented
- Ensure complete coverage
- Prioritize development
- Estimate effort

Be exhaustive - missing features is unacceptable.
```

## Example Usage

### Crypto Exchange Platform Map
```
Based on my research on cryptocurrency exchanges (Binance, Coinbase, Kraken)
and the requirements in docs/REQUIREMENTS.md, create a complete PLATFORM_MAP.

Include:

1. All User Roles
   - Guest
   - Registered User
   - Verified User (KYC)
   - VIP User
   - Support Agent (L1, L2, L3)
   - Compliance Officer
   - Finance Admin
   - Risk Manager
   - Super Admin

2. All Panels/Dashboards
   - Public Website
   - User Trading Platform
   - User Wallet & Portfolio
   - Admin Console
   - Compliance Dashboard
   - Finance Dashboard
   - Support Dashboard
   - Risk Management Dashboard

3. Every Feature Per Panel
   For the Trading Platform alone, include:
   - Order types (market, limit, stop-loss, OCO, etc.)
   - Chart features
   - Order book features
   - Trading pairs management
   - Favorites
   - Price alerts
   - Trade history
   - [Everything else]

4. Critical User Journeys
   - Registration → Verification → First Trade → Withdrawal
   - Deposit → Trade → Withdraw
   - KYC submission → Review → Approval
   - Support ticket creation → Resolution

Be exhaustive. List EVERY feature visible on major exchanges.
This document will be our source of truth.
```

## Expected Output Structure

```markdown
# PLATFORM MAP: [Platform Name]

## User Roles & Access Matrix

| Role | Level | Key Permissions | Limitations |
|------|-------|-----------------|-------------|
| Guest | 0 | View markets, prices | No trading |
| Registered | 1 | Trade, Deposit | No withdrawal |
| Verified | 2 | All trading, Withdraw | Limits apply |
| VIP | 3 | API access, Lower fees | Higher limits |
| Support L1 | Admin | View users, View tickets | Cannot modify accounts |
| Support L2 | Admin | + Modify user data | Cannot handle money |
| Compliance | Admin | KYC approval, Account flags | Read-only on finances |
| Finance | Admin | Wallet management | No user data access |
| Super Admin | Admin | Full access | All operations |

## Panel Breakdown

### 1. Public Website

#### 1.1 Landing Page
- [ ] Hero section with CTA
- [ ] Real-time price ticker
- [ ] Top gainers/losers
- [ ] Trading volume stats
- [ ] Feature highlights
- [ ] Trust indicators (licenses, users, volume)
- [ ] Newsletter signup
- [ ] Language selector
- [ ] Mobile app download links

#### 1.2 Markets Page
- [ ] All trading pairs list
- [ ] Price, 24h change, volume
- [ ] Search/filter
- [ ] Star favorites
- [ ] Chart preview on hover
- [ ] Sort by various metrics
- [ ] Market categories (DeFi, Meme, etc.)

#### 1.3 Trading Page (Logged Out)
- [ ] Limited view of trading interface
- [ ] Login prompt overlay
- [ ] Feature showcase
- [ ] Registration CTA

[Continue exhaustively for every panel...]

### 2. User Platform

#### 2.1 Dashboard
- [ ] Portfolio value (total, available, locked)
- [ ] Portfolio chart (time series)
- [ ] Asset allocation pie chart
- [ ] Recent trades
- [ ] Open orders
- [ ] Price alerts
- [ ] Quick trade widget
- [ ] Market overview
- [ ] Announcements
- [ ] Referral stats
- [ ] Account level progress

#### 2.2 Spot Trading
**Chart Section**
- [ ] TradingView integration
- [ ] Timeframe selection (1m to 1M)
- [ ] Chart types (candlestick, line, etc.)
- [ ] Indicators (MA, RSI, MACD, Bollinger, etc.)
- [ ] Drawing tools
- [ ] Save chart layouts
- [ ] Multiple chart views
- [ ] Full-screen mode

**Order Book Section**
- [ ] Real-time bid/ask prices
- [ ] Depth visualization
- [ ] Order grouping (0.01, 0.1, 1)
- [ ] My orders highlighted
- [ ] Click to fill price
- [ ] Depth chart
- [ ] Recent trades stream

**Order Placement**
- [ ] Market order
- [ ] Limit order
- [ ] Stop-limit order
- [ ] OCO (One-Cancels-Other)
- [ ] Post-only option
- [ ] Time in force (GTC, IOC, FOK)
- [ ] Buy/Sell toggle
- [ ] Percentage selectors (25%, 50%, 75%, 100%)
- [ ] Fee calculation
- [ ] Total calculation
- [ ] Order preview
- [ ] Hotkeys support

**Open Orders Panel**
- [ ] List all open orders
- [ ] Filter by pair, type, date
- [ ] Cancel individual order
- [ ] Cancel all orders
- [ ] Modify order (if supported)
- [ ] Order history link

**Trade History**
- [ ] My trade history
- [ ] Date range filter
- [ ] Export to CSV
- [ ] Trade details modal
- [ ] P&L calculation

#### 2.3 Wallet
**Overview**
- [ ] Total balance (BTC, USD)
- [ ] All assets list
- [ ] Hide small balances toggle
- [ ] Search assets
- [ ] Asset icons
- [ ] Available vs. locked balance
- [ ] USD value per asset
- [ ] Quick actions (Deposit, Withdraw, Trade)

**Deposit**
- [ ] Select asset
- [ ] Generate deposit address
- [ ] QR code
- [ ] Copy address
- [ ] Deposit instructions
- [ ] Network selection (ERC20, TRC20, etc.)
- [ ] Minimum deposit amount
- [ ] Confirmations required
- [ ] Deposit history
- [ ] Deposit not arrived? Support

**Withdraw**
- [ ] Select asset
- [ ] Enter address
- [ ] Address book
- [ ] Network selection
- [ ] Amount input
- [ ] Fee display
- [ ] Receive amount calculation
- [ ] 2FA verification
- [ ] Email confirmation
- [ ] Whitelist check
- [ ] Withdrawal history
- [ ] 24h withdrawal limit display

**Transaction History**
- [ ] All transactions (deposits, withdrawals, trades)
- [ ] Filter by type, asset, date
- [ ] Status indicators
- [ ] Transaction ID
- [ ] Blockchain explorer link
- [ ] Export to CSV

[Continue for every single feature...]

### 3. Admin Platform

#### 3.1 User Management
- [ ] User search (email, ID, name)
- [ ] User list with filters
- [ ] User detail view
- [ ] Account status (active, suspended, banned)
- [ ] KYC status
- [ ] Account balance overview
- [ ] Login history
- [ ] IP history
- [ ] Device history
- [ ] API key management
- [ ] User notes
- [ ] Action history
- [ ] Impersonate user (for support)
- [ ] Manual KYC override
- [ ] Set custom limits
- [ ] Flag suspicious activity
- [ ] Send notification to user

[Continue exhaustively...]

## Feature Dependencies

### Registration Flow
1. Guest lands on site
2. Clicks "Register"
3. Enters email + password (FR-UM-001)
4. Receives verification email (FR-UM-002)
5. Clicks verification link (FR-UM-002)
6. Redirected to dashboard (FR-UM-003)
7. Prompted for KYC (FR-KYC-001)

### Trading Flow
1. User must be logged in (FR-AUTH-001)
2. User must have balance (FR-WALLET-001)
3. User selects pair (FR-TRADE-001)
4. User places order (FR-TRADE-002)
5. Order enters matching engine (FR-TRADE-003)
6. Trade executed (FR-TRADE-004)
7. Balance updated (FR-WALLET-002)
8. Notification sent (FR-NOTIF-001)

## Critical Paths (MVP)
1. User Registration & KYC
2. Deposit
3. Spot Trading
4. Withdrawal
5. Basic Admin Panel
6. Support Tickets

## Future Features (Post-MVP)
- Margin trading
- Futures trading
- Staking
- Earn products
- P2P trading
- NFT marketplace
```

## What to Do with Results
1. Save to `docs/PLATFORM_MAP.md`
2. Review for completeness
3. Prioritize features (MVP vs Future)
4. Use as checklist during development
5. Update as features are implemented
6. Reference in all planning

## Validation Checklist
- [ ] Compared against 3+ competitor platforms
- [ ] Every user role has defined panels
- [ ] Every panel has exhaustive feature list
- [ ] User journeys mapped end-to-end
- [ ] Dependencies identified
- [ ] MVP features clearly marked

## Follow-up Prompts
- "What features did I miss from [competitor name]?"
- "What admin features are needed but not obvious from user interface?"
- "What reporting and analytics features do admins need?"
- "What compliance features are required but often hidden?"
