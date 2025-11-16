# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PersonalStock is a trading platform where users can buy and sell shares in people and vote on their life decisions. Built with React, TypeScript, and Supabase, this application features real-time trading, portfolio management, and social decision-making mechanics.

## Technology Stack

- **Frontend**: React 18 + TypeScript + Vite
- **UI Framework**: shadcn/ui + Radix UI components (50+ components)
- **Styling**: Tailwind CSS v3 with custom gradient themes + @tailwindcss/typography
- **Backend**: Supabase (PostgreSQL + Auth + Real-time + RLS)
- **State Management**: React Query (@tanstack/react-query v5) + React Context
- **Forms**: React Hook Form with Zod validation
- **Charts & Visualization**:
  - TradingView Lightweight Charts v4.2 (professional stock charts)
  - Recharts v2.15 (general data visualization)
- **Routing**: React Router v6
- **Additional Libraries**:
  - date-fns for date manipulation
  - lucide-react for icons
  - next-themes for dark/light mode
  - sonner for toast notifications
  - class-variance-authority for component variants

## Development Commands

```bash
# Development
npm run dev          # Start development server on localhost:8080
npm run build        # Production build
npm run build:dev    # Development build
npm run lint         # ESLint check
npm run preview      # Preview production build

# No test command available - tests need to be set up
```

## Architecture Overview

### Database Schema (Supabase)

Core tables with Row Level Security (RLS) enabled:

- **profiles** - User profiles with trading status (`is_tradeable`, `current_price`, `available_shares`)
- **user_accounts** - Account balances and portfolio values 
- **shares** - Ownership records linking users to their holdings
- **transactions** - Complete trade history with buy/sell records
- **proposals** - Voting proposals for tradeable users
- **votes** - Individual votes with voting power based on shareholding

### Application Structure

```
src/
├── components/           # React components
│   ├── DashboardHeader   # Navigation and user menu
│   ├── PortfolioCard     # Portfolio overview display
│   ├── TradingCard       # Individual trader card with buy/sell
│   ├── MarketTicker      # Market data display
│   └── ui/              # shadcn/ui component library
├── pages/               # Route components
│   ├── Index.tsx        # Dashboard with portfolio overview
│   ├── Trade.tsx        # Trading interface with search/filters
│   ├── Auth.tsx         # Authentication forms
│   └── NotFound.tsx     # 404 page
├── contexts/
│   └── AuthContext.tsx           # Supabase auth state management
├── utils/                        # Utility functions and business logic
│   ├── tradeExecution.ts         # Original trading logic and validation
│   ├── improvedTradeExecution.ts # Enhanced trading with rollback
│   ├── debugTrading.ts           # Trading diagnostics and debugging
│   ├── chartDataAggregation.ts   # OHLCV data processing
│   ├── technicalIndicators.ts    # Technical analysis calculations
│   └── marketUtils.ts            # Market hours and status utilities
├── hooks/                        # Custom React hooks
├── lib/                          # Shared utilities and helpers
└── integrations/
    └── supabase/                 # Supabase client and TypeScript types
```

### Key Features

**Trading System**:
- Real-time share trading with instant balance updates
- Portfolio tracking with profit/loss calculations
- Market cap calculations and share availability
- Transaction history and trade validation
- Enhanced trade execution with automatic rollback on failures
- Comprehensive debugging tools for diagnosing trading issues
- Share count consistency validation and automatic repair
- Detailed transaction logging for audit trails

**User Management**:
- Supabase authentication with email/password
- Automatic profile and account creation on signup
- Users can opt-in to become "tradeable" (issue shares)
- Default starting balance: $1,000

**Social Features** (Partially Implemented):
- Voting system for shareholder decision-making
- Proposals with multiple choice options
- Voting power based on share ownership

## Development Patterns

### Authentication Flow
1. AuthContext manages Supabase auth state
2. Protected routes redirect to `/auth` if not authenticated
3. User profiles auto-created via database trigger on signup
4. RLS policies enforce data access based on `auth.uid()`

### Trading Transaction Flow

**Standard Flow** (using `tradeExecution.ts`):
1. Validate user balance and share availability
2. Update buyer balance and seller's available shares
3. Create/update ownership records in shares table
4. Record transaction for audit trail
5. All operations use optimistic UI updates

**Enhanced Flow** (using `improvedTradeExecution.ts`):
1. **Pre-flight Validation**: Check all constraints before any modifications
   - Verify buyer has sufficient balance
   - Confirm shares are available
   - Validate ownership for sell orders
2. **Transaction Recording**: Create audit trail entry first
3. **Balance Update**: Modify buyer's account with rollback on error
4. **Share Availability**: Update available shares with bounds checking
5. **Ownership Records**: Create or update shares table with proper averaging
6. **Automatic Rollback**: Any failure triggers complete transaction reversal

### State Management
- **Global State**: AuthContext for user session
- **Server State**: React Query for API data with automatic caching
- **Form State**: React Hook Form for all user inputs
- **UI State**: Component-level useState for interactions

### Data Fetching Patterns
```typescript
// Example: Fetch trading data with React Query pattern
const { data: profiles } = await supabase
  .from('profiles')
  .select('*')
  .eq('is_tradeable', true)
  .order('market_cap', { ascending: false });
```

## Important Configuration

### Supabase Setup
- Project ID: `lkkslcmifoyfasizmend`
- RLS enabled on all tables with appropriate policies
- Auto-trigger creates profile + account on user signup
- Database migrations in `supabase/migrations/`

**Migration History**:
- `20250813182716_*.sql` - Initial schema with profiles, accounts, shares, transactions, proposals, votes
- `20250813182934_*.sql` - Additional indexes and constraints
- `20250813182953_*.sql` - RLS policy refinements
- `20250813183011_*.sql` - Transaction triggers and functions
- `20250813183523_*.sql` - Voting system enhancements
- `20250813183707_*.sql` - Portfolio value calculations
- `20250814_fix_trading_rls.sql` - **Critical**: Fixed cross-user trading RLS policies

### TypeScript Configuration
- Path aliases: `@/*` maps to `./src/*`
- Relaxed settings for rapid development:
  - `noImplicitAny: false`
  - `strictNullChecks: false`
  - `noUnusedLocals: false`

### Vite Configuration
- Development server on port 8080
- React SWC plugin for fast refresh
- Lovable tagger for development component tracking

## Development Guidelines for AI Assistants

### When Working with Trading Logic
1. **Always use `improvedTradeExecution.ts`** for new trade implementations - it has proper error handling and rollback
2. **Test trades thoroughly** - Use the debug utilities to verify share counts after changes
3. **Check RLS policies** - Ensure database operations won't be blocked by Row Level Security
4. **Log extensively** - Add console.log statements to track trade execution flow
5. **Consider edge cases**: Zero quantity, negative balances, concurrent trades

### When Debugging Issues
1. **Use `debugTrading.ts` utilities** before making changes:
   ```typescript
   // Check specific user
   await debugUserTradingData('username');

   // Check all tradeable users
   await debugAllTradeableUsers();

   // Fix discrepancies
   await fixShareCountDiscrepancies();
   ```
2. **Check browser console** for detailed trade execution logs
3. **Verify RLS policies** in Supabase dashboard if queries fail
4. **Review recent migrations** in `supabase/migrations/` for schema changes

### When Adding New Features
1. **Follow existing patterns** - Use React Query for data fetching, React Hook Form for forms
2. **Maintain TypeScript types** - Update `integrations/supabase/types` if schema changes
3. **Add to navigation** - Update `DashboardHeader.tsx` for new routes
4. **Consider mobile** - All UI should be responsive (Tailwind mobile-first)
5. **Use shadcn/ui components** - Don't create custom components if shadcn has equivalent

### Code Organization Principles
- **Components**: Reusable UI elements only, minimal business logic
- **Pages**: Route-level components, orchestrate data fetching and layout
- **Utils**: Pure functions for business logic, calculations, data transformations
- **Contexts**: Global state management only (auth, theme, etc.)
- **Hooks**: Reusable stateful logic, custom React patterns

### Security Reminders
- **Never bypass RLS** - Don't use service role key in client code
- **Validate on client AND server** - Client validation for UX, RLS for security
- **Sanitize user input** - Especially for profile updates and proposal creation
- **Check authorization** - Verify user owns resources before modifications

## Development Notes

### Mock Data Usage
- Price changes and performance metrics use `Math.random()` for demo purposes
- Replace with real market data APIs in production

### Security Considerations
- Supabase client keys are exposed (normal for public apps)
- RLS policies prevent unauthorized data access
- Trade validation happens client-side (add server-side validation)

### Styling System
- Custom Tailwind theme with gradient colors
- Component variants using `class-variance-authority`
- Responsive design with mobile-first approach
- Dark/light theme support via `next-themes`

## Advanced Features

### Professional Stock Charts
- **TradingView Lightweight Charts** integration for professional-grade financial visualization
- **Real-time OHLCV candlestick charts** with automatic data aggregation from transaction history
- **Technical indicators**: SMA (20, 50), EMA, VWAP with toggle controls
- **Volume analysis** with histogram overlay
- **Market status tracking** with pre-market, market hours, after-hours, and weekend detection
- **Interactive timeframes**: 1min, 5min, 15min, 1h, 1d intervals
- **Professional market data display**: Open, High, Low, Close, Volume statistics

### Chart Architecture
```typescript
// Key components for charting system:
src/components/
├── StockChart.tsx           # Main chart component with TradingView integration
├── StockChartModal.tsx      # Full-screen chart modal
└── TradingCard.tsx          # Updated with chart button

src/utils/
├── chartDataAggregation.ts     # OHLCV data processing from transactions
├── technicalIndicators.ts      # SMA, EMA, VWAP, RSI, MACD calculations
├── marketUtils.ts              # Market hours, status, realistic price simulation
├── tradeExecution.ts           # Original trading logic and validation
├── improvedTradeExecution.ts   # Enhanced trading with rollback support
└── debugTrading.ts             # Trading diagnostics and debugging tools
```

### Chart Data Flow
1. **Transaction Aggregation**: Raw trade data → OHLCV candlestick format
2. **Time Interval Processing**: Configurable timeframes with proper time bucketing
3. **Technical Analysis**: Real-time indicator calculations on price data
4. **Market Context**: Realistic market hours and trading session awareness
5. **Sample Data Generation**: Automatic demo data when no real trades exist

### Enhanced Trading System

**Improved Trade Execution** (`improvedTradeExecution.ts`):
- **Multi-step validation**: Pre-flight checks before any database modifications
- **Automatic rollback**: Failed trades automatically reverse all partial changes
- **Comprehensive logging**: Detailed console output for debugging trade issues
- **Constraint verification**: Validates balance, shares, and ownership before execution
- **Transaction integrity**: Ensures data consistency across all related tables

**Trade Execution Flow**:
1. **Step 1 - Validation**: Check buyer balance, share availability, and ownership
2. **Step 2 - Record Transaction**: Create audit trail entry first
3. **Step 3 - Update Balance**: Modify buyer's account balance
4. **Step 4 - Update Shares**: Adjust available shares with bounds checking
5. **Step 5 - Update Ownership**: Create or update shares ownership records

**Rollback Strategy**: If any step fails, all previous changes are automatically reversed by deleting the transaction record and restoring original values.

### Trading Debugging Tools

**Debug Utilities** (`debugTrading.ts`):

```typescript
// Debug a specific user's trading data
debugUserTradingData(username: string): Promise<TradingDebugInfo>

// Check all tradeable users for inconsistencies
debugAllTradeableUsers(): Promise<void>

// Automatically fix share count discrepancies
fixShareCountDiscrepancies(): Promise<void>
```

**Debug Information Provided**:
- User profile and account details
- All owned shares with trader information
- Complete transaction history
- Calculated totals (shares bought, sold, net position)
- Share count discrepancy detection and reporting
- Expected vs actual available shares comparison

**Usage Example**:
```typescript
// In browser console
import { debugUserTradingData } from '@/utils/debugTrading';
const info = await debugUserTradingData('username');
console.log(info);
```

### Row Level Security (RLS) Enhancements

**Cross-User Trading Policy** (Migration: `20250814_fix_trading_rls.sql`):
- Updated RLS to allow authenticated users to modify `available_shares` of tradeable users
- Maintains security while enabling proper trade execution
- Users can still only update their own profile fields (except during trades)
- Prevents unauthorized access to non-tradeable user data

**Policy Structure**:
```sql
-- Users can update their own profiles
CREATE POLICY "Users can update their own profile" ON profiles
FOR UPDATE USING (auth.uid() = user_id);

-- Allow trading operations on tradeable users
CREATE POLICY "Allow trading updates to available shares" ON profiles
FOR UPDATE USING (is_tradeable = true);
```

### Planned Features

**Future Routes** (Currently Placeholders):
- `/vote` - Voting interface for shareholder proposals
- `/leaderboard` - Rankings and performance metrics

### Known Limitations & Improvements Needed
- Consider moving trade execution to Supabase database functions for true atomicity
- Add server-side validation in addition to client-side checks
- Implement comprehensive test suite for trading logic
- Add rate limiting for trade operations
- Consider implementing optimistic locking for concurrent trades
- Sample data used for demo purposes when no real transaction history exists

### Common Troubleshooting Scenarios

**Issue: "Failed to update share availability" during trades**
- **Cause**: RLS policy blocking cross-user updates
- **Solution**: Verify `20250814_fix_trading_rls.sql` migration has been applied
- **Check**: User must have `is_tradeable = true` in profiles table

**Issue: Share count discrepancies**
- **Cause**: Partial transaction failures or manual database edits
- **Solution**: Run `fixShareCountDiscrepancies()` from `debugTrading.ts`
- **Prevention**: Always use `improvedTradeExecution.ts` which has rollback

**Issue: "Insufficient funds" when user has balance**
- **Cause**: Balance check happening on stale data
- **Solution**: Refresh user account data before trade attempt
- **Check**: Verify `user_accounts` table has correct balance

**Issue: Charts not displaying data**
- **Cause**: No transaction history for the user
- **Solution**: System automatically generates sample data for demo
- **Check**: Verify transactions exist in database for real data

**Issue: RLS policy denying read access**
- **Cause**: User not authenticated or trying to access private data
- **Solution**: Check auth state in `AuthContext`
- **Verify**: Ensure user is logged in and session is valid

### Recent Enhancements (Last Updated: 2025-11-16)
1. **Enhanced Trade Execution**: Added `improvedTradeExecution.ts` with rollback support and multi-step validation
2. **Debug Tooling**: Implemented comprehensive trading diagnostics in `debugTrading.ts`
3. **RLS Policy Fixes**: Resolved cross-user trading restrictions while maintaining security
4. **Professional Charting**: Integrated TradingView Lightweight Charts with technical indicators
5. **Transaction Logging**: Added detailed console logging throughout trade execution process

### Quick Reference: Key File Locations

**Trading & Business Logic**:
- Trade execution: `src/utils/improvedTradeExecution.ts`
- Trade debugging: `src/utils/debugTrading.ts`
- Chart data: `src/utils/chartDataAggregation.ts`

**UI Components**:
- Main dashboard: `src/pages/Index.tsx`
- Trading interface: `src/pages/Trade.tsx`
- Trading card: `src/components/TradingCard.tsx`
- Stock charts: `src/components/StockChart.tsx`

**Configuration**:
- Supabase client: `src/integrations/supabase/client.ts`
- Auth context: `src/contexts/AuthContext.tsx`
- Routes: `src/App.tsx`

**Database**:
- Schema: `supabase/migrations/20250813182716_*.sql`
- RLS fix: `supabase/migrations/20250814_fix_trading_rls.sql`

This is a Lovable-generated project with automatic deployment and version control integration.