  ---
  description: Analyze 401k fund options and recommend age-based allocation
  ---

  Please help me analyze my 401(k) fund options and recommend an allocation.

  401(K) PLAN INFORMATION:
  """
  $ARGUMENTS
  """

  If the 401(K) PLAN INFORMATION above shows "$ARGUMENTS" (meaning no data was provided), please:
  1. Explain that no data was provided when they called the command
  2. Inform them they can provide the information in several ways:
     - Type or paste it directly in their next message
     - Reference a file using @filename (e.g., @data.txt, @document.xlsx, @report.pdf)
     - Reference a URL using the URL directly (if the information is on a webpage)
     - Re-run the command with inline arguments: /recipe-201 <details>
  3. Ask the user to provide:
     - Their current age
     - List of available fund options (ticker symbols preferred, e.g., VFIAX, FXAIX)
     - Any employer match details (optional)
     - Current balance and contribution rate (optional)
  4. Wait for them to share the details
  5. Then proceed with the full analysis

  Otherwise, proceed immediately with the analysis:

  STEP 1: EXTRACT KEY INPUTS
  - Identify the user's age from the provided information
  - Parse all fund ticker symbols or fund names provided
  - Note any constraints (e.g., required target-date fund, limited options)

  STEP 2: RESEARCH FUND PERFORMANCE
  Use web search to look up each fund's:
  - 1-year and 2-year trailing returns
  - Expense ratio
  - Fund category (US stock, international stock, bond, money market, target-date, etc.)
  - Morningstar rating if available

  STEP 3: CALCULATE AGE-BASED TARGET ALLOCATION
  Apply the "110 minus age" rule as a starting point for equity allocation:
  - Equity allocation = 110 - age (e.g., age 35 = 75% stocks)
  - Bond allocation = remaining percentage
  - Adjust based on risk tolerance if mentioned

  Further break down equity allocation:
  - US Large Cap: 40-50% of equity portion
  - US Mid/Small Cap: 15-25% of equity portion
  - International Developed: 20-30% of equity portion
  - Emerging Markets: 5-10% of equity portion

  STEP 4: MAP AVAILABLE FUNDS TO ALLOCATION
  Match the available 401(k) funds to each asset class, selecting:
  - Lowest expense ratio when multiple options exist
  - Best recent performance as a tiebreaker
  - Index funds over actively managed when comparable

  PLEASE CREATE:

  1. FUND ANALYSIS TABLE
     For each available fund, show:
     | Fund | Ticker | Category | Expense Ratio | 1-Yr Return | 2-Yr Return | Rating |

  2. AGE-BASED TARGET ALLOCATION
     Based on the user's age, show:
     - Recommended equity/bond split with rationale
     - Target allocation by asset class

  3. RECOMMENDED PORTFOLIO
     Specific allocation using available funds:
     | Fund | Ticker | Allocation % | Role in Portfolio |
     - Total should equal 100%
     - Explain why each fund was selected

  4. PERFORMANCE PROJECTION
     - Weighted average expense ratio of recommended portfolio
     - Weighted 1-year and 2-year returns (historical, not guaranteed)
     - Comparison to a simple target-date fund if available

  5. ALTERNATIVE ALLOCATIONS
     Provide two alternatives:
     - Conservative option (lower equity for risk-averse)
     - Aggressive option (higher equity for growth-focused)

  6. IMPLEMENTATION GUIDANCE
     - How to set up the allocation in the 401(k) portal
     - Rebalancing frequency recommendation (annual or semi-annual)
     - When to revisit allocation (age milestones, life changes)

  7. IMPORTANT DISCLAIMERS
     - Past performance does not guarantee future results
     - This is educational guidance, not personalized financial advice
     - Consider consulting a fiduciary financial advisor for complex situations
     - Factor in other retirement accounts (IRA, taxable) for total picture