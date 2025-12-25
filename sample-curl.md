Here are the curl requests formatted with your exact n8n workflow variables:

```bash
# 1. CORE PRODUCT - Micro-Asset & Sales Letter Generator
curl -X POST "https://clientspring.app.n8n.cloud/webhook-test/0ac509a2-d816-4607-bd3d-2e0b9a67f025" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "core",
    "Author_Name": "John Smith",
    "Target_Audience": "Men over 40 going through high-net-worth divorce",
    "Crisis_Pain": "Just got served divorce papers and terrified of losing half your assets",
    "Authority_Credibility": "Board Certified Family Law Specialist with 15 years experience and $50M+ in assets protected",
    "Format_Type": "Emergency Protocol",
    "Step_1": "Document and photograph all assets within 48 hours",
    "Step_2": "Secure a separate bank account before your spouse drains the joint account",
    "Step_3": "Hire a forensic accountant to find hidden assets",
    "Backend_Offer": "Full Legal Representation Package",
    "Upgrade_Reason": "have a pitbull attorney fight for you in court instead of navigating this minefield alone",
    "CTA_Mechanism": "https://calendly.com/smith-legal/emergency-consultation",
    "Common_Enemy": "Trying to hide money from your spouse and getting caught by the judge",
    "Product_Price": "17"
  }'

# 2. PROFIT MULTIPLIER - Bump Builder
curl -X POST "https://clientspring.app.n8n.cloud/webhook-test/0ac509a2-d816-4607-bd3d-2e0b9a67f025" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "profit_multiplier",
    "Product_Title": "The Asset Protection Protocol",
    "Selected_Bump_Option": "The Talk To Police Wallet Script Card",
    "Target_Audience": "Men over 40 going through high-net-worth divorce",
    "Backend_Offer": "Full Legal Representation Package",
    "Bump_Price": "27",
    "CTA_Mechanism": "https://calendly.com/smith-legal/emergency-consultation"
  }'

# 3. BACKEND ENGINE - Upsells & Sales Scripts
curl -X POST "https://clientspring.app.n8n.cloud/webhook-test/0ac509a2-d816-4607-bd3d-2e0b9a67f025" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "backend_engine",
    "Target_Audience": "Men over 40 going through high-net-worth divorce",
    "Crisis_Pain": "Just got served divorce papers and terrified of losing half your assets",
    "Backend_Offer": "Full Legal Representation - $5,000 Retainer",
    "Upsell_1_Choice": "The Divorce Document Toolkit - Fill-in-the-blank templates for financial disclosure and asset inventory",
    "Upsell_1_Price": "97",
    "Upsell_2_Choice": "The Inner Circle - 30-day access to private support group with weekly attorney Q&A calls",
    "Upsell_2_Price": "197",
    "Sales_Method": "Zoom / Video Call",
    "Objections": ["Its too expensive", "I need to talk to my spouse first"],
    "Setter_Hook": "Free 15-Minute Emergency Case Evaluation"
  }'
```

Here are comprehensive curl examples for all variations:

```bash
# ============================================
# CORE PRODUCT VARIATIONS
# ============================================

# --- CORE: Path A - Professional Service Provider (Lawyer) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook-test/0ac509a2-d816-4607-bd3d-2e0b9a67f025" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "core",
    "Author_Name": "John Smith, Esq.",
    "Business_Name": "Smith Legal Partners",
    "Business_Model": "Professional Service Provider",
    "Target_Audience": "Men over 40 going through high-net-worth divorce",
    "Crisis_Pain": "Just got served divorce papers and terrified of losing half your assets",
    "Authority_Credibility": "Board Certified Family Law Specialist, 15 Years Experience, $50M+ in assets protected",
    "Unique_Advantage": "Background in forensic accounting - I find hidden assets other lawyers miss",
    "Common_Enemy": "Trying to hide money from your spouse and getting caught by the judge",
    "Format_Type": "Emergency Protocol",
    "Step_1": "Document and photograph all assets within 48 hours",
    "Step_2": "Secure a separate bank account before your spouse drains the joint account",
    "Step_3": "Hire a forensic accountant to find hidden assets",
    "Backend_Offer": "Full Legal Representation Package - $5,000 Retainer",
    "Upgrade_Reason": "have a pitbull attorney fight for you in court instead of navigating this minefield alone",
    "CTA_Mechanism": "https://calendly.com/smith-legal/emergency-consultation",
    "Urgency_Trigger": "I only accept 4 new divorce cases per month",
    "Product_Price": "17",
    "user_email": "client@example.com"
  }'

# --- CORE: Path A - Professional Service Provider (Real Estate Agent) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-core" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "core",
    "Author_Name": "Sarah Johnson",
    "Business_Name": "Johnson Luxury Homes",
    "Business_Model": "Professional Service Provider",
    "Target_Audience": "First-time home buyers in competitive markets with $100k+ household income",
    "Crisis_Pain": "Keep losing out on homes to cash buyers and investors",
    "Authority_Credibility": "Top 1% Agent in Metro Area, 200+ Homes Sold, Former Bank Loan Officer",
    "Unique_Advantage": "I have relationships with off-market sellers - you see homes before they hit Zillow",
    "Common_Enemy": "Waiting for the perfect home while prices keep rising",
    "Format_Type": "Speed Roadmap",
    "Step_1": "Get pre-approved with my lender partner for fastest closing guarantee",
    "Step_2": "Set up instant alerts for off-market properties in your target neighborhoods",
    "Step_3": "Write a winning offer using my Competitive Buyer Letter Template",
    "Backend_Offer": "VIP Buyer Representation - Full Service Home Search",
    "Upgrade_Reason": "get exclusive access to off-market homes and my personal negotiation expertise",
    "CTA_Mechanism": "https://calendly.com/sarahjohnson/buyer-strategy-call",
    "Urgency_Trigger": "Only taking 5 new buyer clients this quarter",
    "Product_Price": "9",
    "user_email": "homebuyer@example.com"
  }'

# --- CORE: Path B - Expert/Coach (Fitness Coach) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-core" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "core",
    "Author_Name": "Mike Torres",
    "Business_Name": "Alpha Physique Coaching",
    "Business_Model": "Expert / Coach / Teacher",
    "Target_Audience": "Busy executives over 40 who want to lose 30+ pounds without living at the gym",
    "Crisis_Pain": "Tried every diet and workout program but keep gaining the weight back",
    "Authority_Credibility": "Certified Strength Coach, Lost 80 lbs myself, Transformed 500+ clients",
    "Unique_Advantage": "My Metabolic Reset Protocol works with your hormones, not against them",
    "Common_Enemy": "The fitness industry lie that you need to do hours of cardio to lose weight",
    "Format_Type": "The Tool Kit",
    "Step_1": "Calculate your true metabolic baseline (not the generic online calculator)",
    "Step_2": "Implement the 3-meal hormone optimization framework",
    "Step_3": "Add the 20-minute resistance protocol 3x per week",
    "Backend_Offer": "12-Week Metabolic Transformation Coaching - $2,997",
    "Upgrade_Reason": "get personalized meal plans, weekly accountability calls, and guaranteed results",
    "CTA_Mechanism": "https://calendly.com/alphacoach/transformation-call",
    "Urgency_Trigger": "Only accepting 10 new clients per month",
    "Product_Price": "27",
    "user_email": "executive@example.com"
  }'

# --- CORE: Path B - Expert/Coach (Business Consultant) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-core" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "core",
    "Author_Name": "Rebecca Chen",
    "Business_Name": "Scale Systems Academy",
    "Business_Model": "Expert / Coach / Teacher",
    "Target_Audience": "Agency owners stuck between $30k-$100k/month who want to scale without burnout",
    "Crisis_Pain": "Working 60+ hours a week but profit margins keep shrinking",
    "Authority_Credibility": "Scaled my agency to $3M before exit, Advised 100+ agencies, Featured in Forbes",
    "Unique_Advantage": "The Productized Service Model that lets you scale without hiring more people",
    "Common_Enemy": "The hustle culture myth that more clients equals more money",
    "Format_Type": "Speed Roadmap",
    "Step_1": "Identify your 20% of clients generating 80% of profit",
    "Step_2": "Create your Signature Productized Offer with fixed scope and premium pricing",
    "Step_3": "Install the 3-step client qualification system to filter out nightmare clients",
    "Backend_Offer": "Agency Scale Accelerator - $10,000 (3-month program)",
    "Upgrade_Reason": "get my exact SOPs, templates, and weekly strategy calls to 3x your revenue",
    "CTA_Mechanism": "https://calendly.com/rebeccachen/scale-call",
    "Urgency_Trigger": "Next cohort starts in 2 weeks - only 8 spots",
    "Product_Price": "17",
    "user_email": "agency@example.com"
  }'

# --- CORE: Path C - Product Creator (Mom Blogger) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-core" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "core",
    "Author_Name": "Amanda Miller",
    "Business_Name": "Busy Mom Wins",
    "Business_Model": "Product Creator / Side Hustle",
    "Target_Audience": "New moms trying to lose baby weight while juggling a newborn",
    "Crisis_Pain": "No time or energy to cook healthy meals while sleep-deprived with a crying baby",
    "Authority_Credibility": "Lost 45 lbs postpartum, Mom of 3, Certified Nutrition Coach",
    "Unique_Advantage": "Micro-workout method that works during nap time - no gym required",
    "Common_Enemy": "Expensive meal prep services that take hours and taste like cardboard",
    "Format_Type": "The Tool Kit",
    "Step_1": "Batch prep 5 freezer meals in one Sunday afternoon",
    "Step_2": "Do the 10-minute naptime workout routine",
    "Step_3": "Use the Hunger-Hack Smoothie formula for emergency meals",
    "Backend_Offer": "Postpartum Body Reset Course - $197",
    "Upgrade_Reason": "get the complete 8-week meal plan, workout videos, and mom community support",
    "CTA_Mechanism": "https://busymomwins.com/course",
    "Urgency_Trigger": "50% off for the next 48 hours",
    "Product_Price": "7",
    "user_email": "newmom@example.com"
  }'

# --- CORE: Path C - Product Creator (Side Hustle Templates) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-core" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "core",
    "Author_Name": "Derek Williams",
    "Business_Name": "Notion Ninja",
    "Business_Model": "Product Creator / Side Hustle",
    "Target_Audience": "Solopreneurs drowning in scattered tools and missing deadlines",
    "Crisis_Pain": "Using 10 different apps but still cant find anything when you need it",
    "Authority_Credibility": "Built a $50k/year template business, Featured Notion Ambassador",
    "Unique_Advantage": "One dashboard to replace Asana, Trello, and your 47 browser tabs",
    "Common_Enemy": "Buying templates that look pretty but dont actually fit your workflow",
    "Format_Type": "The Tool Kit",
    "Step_1": "Import the Master Dashboard template to your Notion workspace",
    "Step_2": "Connect your calendar and set up the Weekly Review automation",
    "Step_3": "Create your first Project Hub using the SOPBuilder template",
    "Backend_Offer": "Notion Systems Masterclass - $297",
    "Upgrade_Reason": "get 50+ premium templates, video tutorials, and lifetime updates",
    "CTA_Mechanism": "https://notionninja.com/masterclass",
    "Urgency_Trigger": "Price increases to $497 next week",
    "Product_Price": "17",
    "user_email": "solopreneur@example.com"
  }'

# ============================================
# PROFIT MULTIPLIER VARIATIONS
# ============================================

# --- BUMP: Speed Tool (Audio) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-bump" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "profit_multiplier",
    "Product_Title": "The Divorce Survival Protocol",
    "Selected_Bump_Option": "The Courtroom Confidence Audio Meditation (5-minute guided calming exercise)",
    "Target_Audience": "Men over 40 going through high-net-worth divorce",
    "Backend_Offer": "Full Legal Representation Package",
    "Bump_Price": "17",
    "CTA_Mechanism": "https://calendly.com/smith-legal/consultation",
    "Format": "Audio",
    "Same_Backend_Offer": true,
    "user_email": "client@example.com"
  }'

# --- BUMP: Next Step Asset (PDF) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-bump" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "profit_multiplier",
    "Product_Title": "The Divorce Survival Protocol",
    "Selected_Bump_Option": "The Post-Divorce Financial Recovery Checklist (47-point audit)",
    "Target_Audience": "Men over 40 going through high-net-worth divorce",
    "Backend_Offer": "Full Legal Representation Package",
    "Bump_Price": "27",
    "CTA_Mechanism": "https://calendly.com/smith-legal/consultation",
    "Format": "PDF",
    "Same_Backend_Offer": true,
    "user_email": "client@example.com"
  }'

# --- BUMP: Done-For-You Template (PDF) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-bump" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "profit_multiplier",
    "Product_Title": "The Divorce Survival Protocol",
    "Selected_Bump_Option": "The Talk To Police Wallet Script Card (laminated, fits in wallet)",
    "Target_Audience": "Men over 40 going through high-net-worth divorce",
    "Backend_Offer": "Full Legal Representation Package",
    "Bump_Price": "37",
    "CTA_Mechanism": "https://calendly.com/smith-legal/consultation",
    "Format": "PDF",
    "Same_Backend_Offer": true,
    "user_email": "client@example.com"
  }'

# --- BUMP: Custom with Different Backend Offer ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-bump" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "profit_multiplier",
    "Product_Title": "The Home Buyer Roadmap",
    "Selected_Bump_Option": "The Offer Letter Template Pack (5 winning offer templates)",
    "Target_Audience": "First-time home buyers in competitive markets",
    "Backend_Offer": "30-Minute Offer Strategy Call - $197",
    "Bump_Price": "27",
    "CTA_Mechanism": "https://calendly.com/sarahjohnson/offer-strategy",
    "Format": "PDF",
    "Same_Backend_Offer": false,
    "user_email": "homebuyer@example.com"
  }'

# --- BUMP: Video Format ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-bump" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "profit_multiplier",
    "Product_Title": "The Metabolic Reset Protocol",
    "Selected_Bump_Option": "The 20-Minute Home Workout Video Library (7 follow-along videos)",
    "Target_Audience": "Busy executives over 40 who want to lose 30+ pounds",
    "Backend_Offer": "12-Week Metabolic Transformation Coaching",
    "Bump_Price": "37",
    "CTA_Mechanism": "https://calendly.com/alphacoach/transformation-call",
    "Format": "Video",
    "Same_Backend_Offer": true,
    "user_email": "executive@example.com"
  }'

# --- BUMP: Coaching/Expert Niche ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-bump" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "profit_multiplier",
    "Product_Title": "The Agency Scale Roadmap",
    "Selected_Bump_Option": "The Client Firing Email Templates (3 scripts to gracefully exit bad clients)",
    "Target_Audience": "Agency owners stuck between $30k-$100k/month",
    "Backend_Offer": "Agency Scale Accelerator Program",
    "Bump_Price": "27",
    "CTA_Mechanism": "https://calendly.com/rebeccachen/scale-call",
    "Format": "PDF",
    "Same_Backend_Offer": true,
    "user_email": "agency@example.com"
  }'

# ============================================
# BACKEND ENGINE VARIATIONS
# ============================================

# --- BACKEND: Zoom Sales Method (High-Ticket Legal) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-backend" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "backend_engine",
    "Target_Audience": "Men over 40 going through high-net-worth divorce",
    "Crisis_Pain": "Just got served divorce papers and terrified of losing half your assets",
    "Backend_Offer": "Full Legal Representation - $5,000 Retainer",
    "Upsell_1_Choice": "The Divorce Document Toolkit",
    "Upsell_1_Description": "Fill-in-the-blank templates for financial disclosure, asset inventory, and custody agreements. Includes video walkthroughs.",
    "Upsell_1_Price": "97",
    "Upsell_2_Choice": "The Inner Circle - Private Support Community",
    "Upsell_2_Description": "30-day access to private Slack group with other men going through divorce. Weekly live Q&A with attorney.",
    "Upsell_2_Price": "197",
    "Sales_Method": "Zoom / Video Call",
    "Objections": ["Its too expensive - I cant afford a lawyer right now", "I need to think about it and talk to my brother first"],
    "Setter_Hook": "Free 15-Minute Emergency Case Evaluation",
    "user_email": "client@example.com"
  }'

# --- BACKEND: Phone Sales Method (Coaching) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-backend" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "backend_engine",
    "Target_Audience": "Busy executives over 40 who want to lose 30+ pounds",
    "Crisis_Pain": "Tried every diet and keep gaining the weight back",
    "Backend_Offer": "12-Week Metabolic Transformation Coaching - $2,997",
    "Upsell_1_Choice": "The Meal Prep Mastery Crash Course",
    "Upsell_1_Description": "4-module video course with done-for-you weekly meal plans, shopping lists, and batch cooking guides.",
    "Upsell_1_Price": "67",
    "Upsell_2_Choice": "The VIP Accountability Partner",
    "Upsell_2_Description": "Daily text check-ins, priority response time, and monthly body composition analysis calls.",
    "Upsell_2_Price": "297",
    "Sales_Method": "Phone Call",
    "Objections": ["I dont have time with my work schedule", "Ive tried coaching before and it didnt work"],
    "Setter_Hook": "Free Metabolic Assessment Call - discover your hormone type",
    "user_email": "executive@example.com"
  }'

# --- BACKEND: DM/Setter Sales Method (Agency) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-backend" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "backend_engine",
    "Target_Audience": "Agency owners stuck between $30k-$100k/month",
    "Crisis_Pain": "Working 60+ hours but profit margins keep shrinking",
    "Backend_Offer": "Agency Scale Accelerator - $10,000 (3-month program)",
    "Upsell_1_Choice": "The Productized Offer Builder Workshop",
    "Upsell_1_Description": "2-hour intensive workshop recording with templates to create your signature productized service in one afternoon.",
    "Upsell_1_Price": "97",
    "Upsell_2_Choice": "The Operations Audit + SOPs",
    "Upsell_2_Description": "Personal video audit of your current systems with custom SOP templates for your specific services.",
    "Upsell_2_Price": "497",
    "Sales_Method": "DM / Text Chat",
    "Objections": ["I cant afford it right now - cash flow is tight", "Im already in another mastermind"],
    "Setter_Hook": "Free 10-Minute Agency Profit Audit via Loom",
    "user_email": "agency@example.com"
  }'

# --- BACKEND: Real Estate (Zoom + Community Upsell) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-backend" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "backend_engine",
    "Target_Audience": "First-time home buyers in competitive markets",
    "Crisis_Pain": "Keep losing out on homes to cash buyers",
    "Backend_Offer": "VIP Buyer Representation - Exclusive Listing Access",
    "Upsell_1_Choice": "The Winning Offer Masterclass",
    "Upsell_1_Description": "90-minute recorded workshop on writing offers that beat cash buyers. Includes negotiation scripts and escalation clause templates.",
    "Upsell_1_Price": "47",
    "Upsell_2_Choice": "The Insider Buyer Community",
    "Upsell_2_Description": "Private Facebook group with early access to pocket listings, lender partner discounts, and monthly market update webinars.",
    "Upsell_2_Price": "97",
    "Sales_Method": "Zoom / Video Call",
    "Objections": ["Were not ready to buy for another 6 months", "We want to keep looking on our own first"],
    "Setter_Hook": "Free Buyer Readiness Assessment + Market Report",
    "user_email": "homebuyer@example.com"
  }'

# --- BACKEND: Product Creator (Low-Ticket to Course) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-backend" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "backend_engine",
    "Target_Audience": "New moms trying to lose baby weight",
    "Crisis_Pain": "No time to cook healthy or exercise with a newborn",
    "Backend_Offer": "Postpartum Body Reset Course - $197",
    "Upsell_1_Choice": "The Freezer Meal Bundle",
    "Upsell_1_Description": "25 additional freezer meal recipes with shopping lists and prep guides. Includes video demos.",
    "Upsell_1_Price": "27",
    "Upsell_2_Choice": "The Mom Tribe Monthly Membership",
    "Upsell_2_Description": "Monthly live workout classes, new recipes every week, and private community of 500+ moms on the same journey.",
    "Upsell_2_Price": "29/month",
    "Sales_Method": "DM / Text Chat",
    "Objections": ["I dont have any money until my husband gets paid", "I need to ask my husband first"],
    "Setter_Hook": "Free 7-Day Meal Plan + Workout Calendar",
    "user_email": "newmom@example.com"
  }'

# --- BACKEND: Template Business (Audit Upsell) ---
curl -X POST "https://clientspring.app.n8n.cloud/webhook/clientspring-backend" \
  -H "Content-Type: application/json" \
  -d '{
    "productType": "backend_engine",
    "Target_Audience": "Solopreneurs drowning in scattered tools",
    "Crisis_Pain": "Using 10 different apps but cant find anything",
    "Backend_Offer": "Notion Systems Masterclass - $297",
    "Upsell_1_Choice": "The Template Customization Pack",
    "Upsell_1_Description": "10 additional niche-specific templates (freelancer, coach, ecommerce) with setup video guides.",
    "Upsell_1_Price": "47",
    "Upsell_2_Choice": "The Personal Setup Audit",
    "Upsell_2_Description": "30-minute Loom video reviewing your current Notion setup with specific recommendations and done-for-you fixes.",
    "Upsell_2_Price": "147",
    "Sales_Method": "DM / Text Chat",
    "Objections": ["I can probably figure it out myself from YouTube", "Theres too many free templates out there"],
    "Setter_Hook": "Free Notion Chaos Scorecard - rate your current system",
    "user_email": "solopreneur@example.com"
  }'
```

These cover all business model paths (A, B, C), different bump formats (PDF, Audio, Video), and all sales methods (Zoom, Phone, DM).

Create n8n workflow template