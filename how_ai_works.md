# How the AI Shopping Assistant (Aria) Works

## Overview

Aria is an **Agentic AI Shopping Assistant** that uses function calling (ReAct pattern) to interact with your MongoDB product database. It's powered by **Llama 3.1** (via NVIDIA NIM) and can search, compare, and help customers buy products.

---

## 🔄 Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│ USER (Frontend - React)                                     │
│ "Find me a laptop under $1000"                              │
└─────────────────┬───────────────────────────────────────────┘
                  │ HTTP POST /api/ai/chat
                  │ { message, conversationHistory, JWT token }
                  ▼
┌─────────────────────────────────────────────────────────────┐
│ BACKEND API (Express)                                       │
│ POST /api/ai/chat endpoint                                  │
│ - Validates JWT token                                       │
│ - Extracts customer ID                                      │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│ AGENT LOOP (backend/agent/agentLoop.js)                     │
│                                                             │
│ 1. Build message history with system prompt               │
│ 2. Send to Llama 3.1 via OpenAI SDK                        │
│ 3. AI decides if it needs tools or just respond           │
└─────────────────┬───────────────────────────────────────────┘
                  │
        ┌─────────┴─────────┐
        │                   │
        ▼                   ▼
   TOOL NEEDED         NO TOOL NEEDED
   (Function Call)     (Direct Reply)
        │                   │
        ▼                   └──────┐
┌─────────────────────────────┐   │
│ EXECUTE TOOLS               │   │
│ (backend/agent/tools.js)    │   │
│                             │   │
│ Available Tools:            │   │
│ • searchProducts (MongoDB)  │   │
│ • getProductDetails         │   │
│ • getBestProduct            │   │
│ • compareProducts           │   │
│ • addToCart                 │   │
│ • removeFromCart            │   │
│ • getCart                   │   │
│ • placeOrder                │   │
│ • getCustomerOrders         │   │
│ • getCustomerProfile        │   │
└─────────────────┬───────────┘   │
                  │                │
                  ▼                │
        ┌─────────────────┐        │
        │ SEARCH MONGODB  │        │
        │ (Product Model) │        │
        └────────┬────────┘        │
                 │                 │
                 ▼                 │
        ┌──────────────────┐       │
        │ Return Results   │       │
        │ (10 max items)   │       │
        └────────┬─────────┘       │
                 │                 │
                 ▼                 │
        ┌──────────────────────────┐
        │ Add to Message History   │
        │ (Loop back to AI)        │
        └────────┬─────────────────┘
                 │
                 ▼
        (Does AI need more tools?)
                 │
        ┌────────┴────────┐
        │ YES             │ NO
        ▼                 ▼
     [LOOP]         FINAL RESPONSE
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│ RETURN TO FRONTEND                                          │
│ {                                                           │
│   reply: "Here's a great laptop for you...",               │
│   toolCallsLog: [{ name, args, result }, ...],            │
│   updatedHistory: [...]                                    │
│ }                                                           │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│ FRONTEND (React Component - AIAssistant.jsx)                │
│                                                             │
│ 1. Render AI message with text                            │
│ 2. Show tool badges (🔍 Searching products, ⭐ Finding)   │
│ 3. Display product cards with images                      │
│ 4. Show clickable links to product pages                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 📍 Where Products Are Searched

### Database: MongoDB

**Location:** `backend/models/Product.js`

**Collection:** `products`

**Searchable Fields:**
```javascript
Product Schema:
{
  name: String,           // 🔍 Searched
  description: String,    // 🔍 Searched
  category: String,       // 🔍 Filtered
  price: Number,          // 🔍 Filtered (min/max)
  brand: String,          // 🔍 Searched
  rating: Number,         // ⭐ Sorted
  reviewCount: Number,    // 📊 Sorted
  stock: Number,          // 📦 Checked
  imageUrl: String,       // 📸 Displayed
  tags: Array,            // 🏷️ Optional
}
```

---

## 🔍 How Products Are Found

### 1. **searchProducts** Tool

**What it does:** Full-text search across multiple fields

**Search Strategy:**
```javascript
User: "Find me a laptop"
                ↓
AI calls: searchProducts({ query: "laptop" })
                ↓
Backend splits query: ["laptop"]
                ↓
MongoDB Query:
{
  $and: [
    {
      $or: [
        { name: { $regex: /laptop/i } },
        { description: { $regex: /laptop/i } },
        { brand: { $regex: /laptop/i } },
        { category: { $regex: /laptop/i } }
      ]
    }
  ]
}
                ↓
Returns: Up to 10 matching products
(sorted by newest first)
```

**Parameters:**
```javascript
{
  query: "laptop",           // 1-2 word keyword
  category: "Electronics",   // Optional filter
  minPrice: 500,             // Optional price range
  maxPrice: 1500,            // Optional price range
  sort: "rating"             // price_asc, price_desc, rating
}
```

---

### 2. **getBestProduct** Tool

**What it does:** Finds THE SINGLE BEST product matching criteria

**Uses:**
- When user says: "Find the best laptop under $1000"
- When user says: "What's the top rated product?"

**Algorithm:**
```javascript
1. Apply filters (query, category, maxPrice)
2. Ensure stock > 0
3. Sort by:
   - If preferLowPrice = true:  [price: low-to-high, rating: high-to-low]
   - If preferLowPrice = false: [rating: high-to-low, reviewCount: high-to-low]
4. Return TOP 1 product
```

---

### 3. **compareProducts** Tool

**What it does:** Compares multiple products side-by-side

**Used for:**
```
User: "Compare these 3 laptops"
                ↓
AI calls: compareProducts({ 
  productIds: ["id1", "id2", "id3"] 
})
                ↓
Returns comparison of:
- Price
- Rating
- Stock
- Description
- Key features
```

---

### 4. **getProductDetails** Tool

**What it does:** Get full information about ONE product

**Used for:**
```
User: "Tell me more about the Dell laptop"
                ↓
AI calls: getProductDetails({ productId: "xyz123" })
                ↓
Returns: Complete product information
- Full description
- Brand, category, tags
- Stock level
- Customer reviews count
```

---

## 🧠 How AI Decides What Tool to Use

### System Prompt (Instructions to AI)

The AI receives these critical directives:

```
"CRITICAL DIRECTIVES:
1. YOU CAN ONLY SELL WHAT IS IN THE DATABASE. 
   Zero outside knowledge.
2. NEVER mention a product unless it was RETURNED BY A TOOL.
3. If user asks about a product, MUST call searchProducts 
   or getBestProduct BEFORE answering.
4. If tool returns 0 products, MUST tell user 
   'we do not carry this item'.
   DO NOT invent an alternative.
5. Never reveal raw database IDs to user."
```

### Decision Tree

```
User: "Find me a yoga mat"
        ↓
AI thinks: "User wants to search"
        ↓
AI chooses: searchProducts({ query: "yoga" })
        ↓
If 0 results:
  AI: "Sorry, we don't carry yoga mats"
        ↓
If results found:
  AI: "Great! Here are our yoga mats..." 
       + shows images + links to product pages
```

---

## 📊 Data Flow: Step-by-Step Example

### Scenario: "Find me the best laptop under $1500"

```
1. FRONTEND (React)
   └─ User types message
   └─ Send to /api/ai/chat with JWT token

2. BACKEND API (Express)
   └─ Validate JWT
   └─ Extract customerId
   └─ Call runAgentLoop()

3. AGENT LOOP #1
   ├─ Build message history:
   │  ├─ System Prompt: "You are Aria, AI shopping assistant..."
   │  └─ User Message: "Find me the best laptop under $1500"
   │
   ├─ Call OpenAI API (Llama 3.1):
   │  └─ "I should search for laptops under $1500"
   │
   └─ AI decides: getBestProduct is the right tool

4. EXECUTE TOOL: getBestProduct
   ├─ Parameters:
   │  ├─ query: "laptop"
   │  ├─ maxPrice: 1500
   │  └─ preferLowPrice: false (prefer highest rated)
   │
   ├─ Search MongoDB:
   │  └─ db.products.find({
   │     name/description/brand: /laptop/i,
   │     price: { $lte: 1500 },
   │     stock: { $gt: 0 }
   │   }).sort({ rating: -1, reviewCount: -1 })
   │
   └─ Results:
      └─ Found: Dell XPS 13 (Rating: 4.8/5)

5. AGENT LOOP #2
   ├─ Add tool result to message history
   ├─ Call OpenAI API again
   └─ AI: "Here's the best laptop we have under $1500:
         The Dell XPS 13 with 4.8★ rating..."

6. NO MORE TOOLS NEEDED
   └─ AI responds with final answer

7. RETURN TO FRONTEND
   ├─ reply: "Here's the best laptop..."
   ├─ toolCallsLog: [
   │    {
   │      name: "getBestProduct",
   │      args: { query, maxPrice, preferLowPrice },
   │      result: { found: true, recommendation: {...} }
   │    }
   │  ]
   └─ updatedHistory: [user msg, AI response]

8. FRONTEND RENDERS
   ├─ Show AI message text
   ├─ Show ⭐ "Finding best match" badge
   ├─ Display product card with:
   │  ├─ Product image (clickable link)
   │  ├─ Name, Price, Rating
   │  └─ Link to full product page
   └─ Chat bubble shows everything
```

---

## 🛠️ All Available Tools

| Tool | Purpose | Searches | Returns |
|------|---------|----------|---------|
| **searchProducts** | List matching products | name, description, brand, category | Up to 10 products |
| **getBestProduct** | Find single best product | name, description, brand, category | 1 product (highest rated) |
| **getProductDetails** | Full info about 1 product | By ID or name | Complete product data |
| **compareProducts** | Side-by-side comparison | Multiple product IDs | Comparison table |
| **addToCart** | Add item to cart | - | Cart confirmation |
| **removeFromCart** | Remove from cart | - | Updated cart |
| **getCart** | View current cart | - | All items in cart |
| **placeOrder** | Checkout | - | Order confirmation |
| **getCustomerOrders** | View order history | - | Past orders |
| **getCustomerProfile** | View customer info | - | Name, email, address |

---

## 🚫 Anti-Hallucination Protections

The AI is protected from inventing products:

### 1. **Tool-First Architecture**
- AI must call search tools before suggesting anything
- Can only recommend products that came from database

### 2. **Zero External Knowledge**
- System prompt forbids using general knowledge
- Example: If user asks for "iPhone" but you don't sell them:
  ```
  User: "Do you have iPhones?"
  AI: "Let me search..." → searchProducts({ query: "iphone" })
  Tool returns: 0 results
  AI: "Sorry, we don't carry iPhones"
  (NOT: "Well, iPhones are great, here's what you should get...")
  ```

### 3. **Strict Verification**
- AI tracks which products came from tools
- Never mentions products not returned by search
- Logs every tool call (visible to frontend)

### 4. **Max Iterations Cap**
- Loop stops after 10 tool calls (prevents infinite loops)
- Falls back to safe message if something goes wrong

---

## 📡 Frontend Integration

### AIAssistant.jsx Component

**Shows:**
- 💬 Chat messages
- 🔍 Tool badges when AI is searching
- 📸 Product images with links
- ✅ Tool results (what the AI "sees")

**Example UI:**
```
┌─ AI: "Searching products..." ─┐
│ [🔍 Searching products] (query: "laptop")
│                              │
│ Here are our laptops:        │
│ [Product Card 1]             │
│ [Product Card 2]             │
│ [Product Card 3]             │
└──────────────────────────────┘
```

---

## 🔒 Security & Validation

✅ **JWT Token** - Only authenticated users can chat
✅ **Customer ID** - AI can only modify own cart/orders
✅ **Database Validation** - Product IDs validated before use
✅ **Error Handling** - All errors caught and returned safely
✅ **Rate Limiting** - Can be added via middleware

---

## 🎯 Example Conversations

### Example 1: Product Search
```
USER: "Show me sports equipment under $100"
  ↓
ARIA: [🔍 Searching products]
  ↓
TOOL: searchProducts({ 
  query: "sports", 
  maxPrice: 100,
  sort: "price_asc"
})
  ↓
ARIA: "Great! Here are affordable sports items:
       1. Yoga Mat - $35
       2. Dumbbells - $45
       3. Resistance Bands - $20"
```

### Example 2: Best Product Recommendation
```
USER: "Find the top-rated electronics gadget"
  ↓
ARIA: [⭐ Finding best match]
  ↓
TOOL: getBestProduct({ 
  query: "gadget", 
  category: "Electronics",
  preferLowPrice: false 
})
  ↓
ARIA: "Our best gadget is the Wireless Speaker Pro
       with 4.9★ rating and 287 reviews!
       Price: $129.99"
```

### Example 3: Add to Cart & Buy
```
USER: "Add that speaker to my cart and buy it"
  ↓
ARIA: [🛒 Adding to cart]
       [✅ Placing order]
  ↓
TOOL1: addToCart({ productId: "..." })
TOOL2: placeOrder({ shippingAddress: {...} })
  ↓
ARIA: "Perfect! I've placed your order.
       Your confirmation number is #12345"
```

---

## 📚 Key Code Files

| File | Purpose |
|------|---------|
| `backend/routes/ai.js` | API endpoint `/api/ai/chat` |
| `backend/agent/agentLoop.js` | Main AI loop (ReAct pattern) |
| `backend/agent/tools.js` | Tool definitions (function schemas) |
| `backend/models/Product.js` | MongoDB schema |
| `frontend/components/AIAssistant.jsx` | Chat UI component |
| `frontend/src/api/axios.js` | API client (sends messages) |

---

## Summary

**How It Works:**
1. User types message in React chat
2. Sent to `/api/ai/chat` endpoint
3. Backend validates JWT and extracts customer ID
4. AI (Llama 3.1) analyzes message and decides which tools to call
5. Tools execute MongoDB queries to find products
6. Results fed back to AI for next response
7. AI writes human-friendly message
8. Frontend displays message + product cards with images
9. User can click to view full product or add to cart

**Where It Searches:**
- MongoDB `products` collection
- Searches: name, description, brand, category
- Filters: price range, stock level, ratings
- Returns: Up to 10 products (most recent first)

**Key Feature:**
- ✅ No hallucinations - AI can only suggest what's in database
- ✅ Agentic - can make multiple tool calls in sequence
- ✅ Beautiful UI - product images render inline in chat
- ✅ Secure - JWT required, customer ID validated
