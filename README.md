# 🌄 BIHANA BAZAAR
### Let the Market Reach the Farmer.

<p align="center">
  <strong>An AI-powered, multilingual agricultural marketplace connecting farmers and consumers in Nepal.</strong>
</p>

<p align="center">
  <a href="https://caller.bihanabajar.mpb.com.np/">📞 AI Caller</a> •
  <a href="https://marketplace.bihanabajar.mpb.com.np/">🛒 Marketplace</a> •
  <a href="https://operator.bihanabajar.mpb.com.np/">⚙️ Operator Dashboard</a>
</p>

---

## 🌱 The Story That Inspired Us

Imagine a woman farmer living in a remote village of Sudurpashchim, Nepal. She grows vegetables on a small piece of land. Every morning, she harvests her crops, places a heavy basket on her head, and walks to the nearest market.

She owns only a basic keypad mobile phone. She cannot operate a smartphone, browse websites, or read complicated digital information. She depends on local traders to tell her the prices of her vegetables, often accepting whatever they offer because she has no reliable way to compare market prices.

She works hard every day, but she doesn't always receive a fair return for her work.

**What if technology could reach her instead of expecting her to learn how to use it?**

What if her phone could ring every morning, and an intelligent voice assistant could simply ask:

*"Good morning! What are you planning to sell today?"*

She answers in her own language: *"Cauliflower."*

The assistant understands her, checks the latest operator-maintained market price, tells her the available price information, and asks whether she has a larger quantity that she would like to sell through Bihana Bazaar.

No application. No complicated interface. No reading required.

**This is the idea behind Bihana Bazaar.**

---

## 🚨 The Problems We Are Solving

Farmers, particularly in rural communities, face interconnected challenges:

| Problem | What it means for farmers |
|---|---|
| Information inequality | They don't know reliable daily market prices. |
| Digital illiteracy | Many cannot operate smartphones or applications. |
| Limited connectivity | Internet access is not always available. |
| Unfair pricing | They often depend on traders for price information. |
| Limited buyer access | Finding consumers beyond local markets is difficult. |
| Market inefficiency | Unsold products and transportation difficulties can cause losses. |

Traditional digital marketplaces solve only part of the problem. They generally expect farmers to come online.

**Bihana Bazaar takes a different approach: we bring agricultural information to farmers, regardless of their technological literacy.**

---

## 💡 Our Solution: Three Connected Platforms

Bihana Bazaar consists of three interconnected platforms working together to create an inclusive agricultural ecosystem.

### 1. 📞 AI Caller — Conversational Agricultural Assistant

**Live:** https://caller.bihanabajar.mpb.com.np/

The AI Caller is the heart of our accessibility approach.

Unlike conventional applications that require users to search, type, and navigate menus, our system communicates through natural voice conversations.

**How the conversation works:**

1. The farmer receives or initiates a voice session.
2. The AI assistant greets the farmer with a natural, human-like voice.
3. It asks: *"What are you going to sell today?"*
4. The farmer responds naturally in their preferred language.
5. The AI understands the spoken response and identifies the agricultural product.
6. It retrieves the corresponding market-price information maintained by the operator.
7. It communicates the available price to the farmer.
8. If the farmer has a larger quantity, the assistant introduces the Bihana Bazaar marketplace as an opportunity to reach potential buyers.

**Key capabilities:**
- Natural, conversational AI voice interaction.
- Speech understanding and spoken responses.
- Agricultural product identification through conversation.
- Access to operator-maintained market prices.
- Multilingual communication.
- Farmer-oriented interaction without complicated application navigation.

**Technology implementation:** The current voice-calling prototype uses WebRTC for real-time audio communication and a TURN server API to support connectivity between participants. AI handles the conversational interaction.

*Implementation note: The current calling experience is a simulated WebRTC voice session, not yet a connection through the public telephone network. Real keypad-phone outreach through PSTN/IVR integration is a future expansion.*

### 2. 🛒 Bihana Marketplace — Connecting Farmers and Consumers

**Live:** https://marketplace.bihanabajar.mpb.com.np/

The marketplace connects agricultural producers directly with people who want to purchase their products.

Unlike the voice interface, this platform is designed for farmers, buyers, and other users who can access the internet through smartphones or computers.

**Marketplace capabilities:**

- Product listing by farmers and sellers.
- Agricultural product information and availability.
- Product quantities and expected prices.
- Product discovery for buyers.
- Connections between real farmers and potential consumers.
- Direct coordination between buyers and sellers.
- Opportunities to sell agricultural products beyond traditional local markets.

**How it works:**

1. A farmer or seller registers on the marketplace.
2. They list their available agricultural products.
3. The operator verifies submitted listings.
4. Buyers browse available agricultural products.
5. Interested buyers connect with the actual sellers.
6. Buyers and sellers coordinate their transactions.

The objective is to create a more transparent marketplace where consumers can discover products directly from their producers.

### 3. ⚙️ Operator Dashboard — Centralized Market Management

**Live:** https://operator.bihanabajar.mpb.com.np/

A reliable agricultural marketplace needs accurate information and proper administration.

The operator dashboard provides the management interface for maintaining the ecosystem.

**Key responsibilities:**

- Verify agricultural product listings.
- Manage marketplace information.
- Determine and update agricultural market prices every day.
- Maintain centralized price information.
- Manage the information used by the AI caller.
- Oversee marketplace activities.

The operator-maintained price database is particularly important: the AI communicates available prices rather than independently inventing market rates.

This creates a connection between daily market-price management, conversational AI, and the digital marketplace.

---

## 🌐 Multilingual Accessibility

Language should never become a barrier between farmers and technology.

Bihana Bazaar incorporates five major languages relevant to its target communities in Sudurpashchim:

| Language | Accessibility |
|---|---|
| नेपाली | Nepali |
| English | English |
| डोटेली | Doteli |
| राना | Rana |
| चौधरी | Chaudhary |

The AI conversational experience is designed to understand and communicate with farmers in these languages.

Our goal is to make technology accessible to people who may never have used a digital application.

---

## 🔄 How Everything Connects

```mermaid
flowchart TD
    A["🌾 Farmers"] --> B["AI Caller"]
    A --> C["Marketplace"]
    D["🛒 Consumers / Buyers"] --> C
    E["⚙️ Operator"] --> F["Operator Dashboard"]

    F --> G["Centralized Market Data"]
    F --> H["Listing Verification"]
    G --> B
    G --> C
    H --> C

    B --> I["Conversational Price Information"]
    C --> J["Farmer-Buyer Connection"]
    J --> K["Agricultural Transactions"]
```

The three platforms serve different users but contribute to one connected agricultural ecosystem.

---

## 👥 Who Can Use Bihana Bazaar?

| User | How they benefit |
|---|---|
| Small-scale farmers | Access agricultural information through voice. |
| Farmers with smartphones | List products and connect with buyers. |
| Large agricultural producers | Reach potential buyers through the marketplace. |
| Consumers | Discover agricultural products from actual producers. |
| Platform operators | Maintain prices, verify listings, and manage the ecosystem. |

**Bihana Bazaar is designed for every farmer who grows crops and every consumer who wants to buy them, regardless of education or digital literacy.**

---

## 🏗️ Technical Architecture

The system combines three interfaces with shared agricultural information and management.

**Voice communication**
- WebRTC for real-time audio communication.
- TURN server API for connectivity support.
- AI-powered conversational interaction.
- Multilingual speech understanding and responses.

**Marketplace**
- Web-based product discovery and listing.
- Farmer and buyer interaction.
- Operator-verified product information.

**Administration**
- Centralized price management.
- Listing verification.
- Marketplace administration.

The architecture separates communication, trading, and administration while connecting them through shared platform data.

---

## 🌍 Expected Social Impact

Bihana Bazaar aims to contribute to:

- **Digital inclusion:** Bringing AI-assisted services closer to people who cannot use smartphones.
- **Price awareness:** Helping farmers understand available market prices before selling.
- **Market accessibility:** Connecting rural producers with potential consumers.
- **Transparency:** Improving access to agricultural product and price information.
- **Economic opportunities:** Creating additional selling opportunities for small-scale farmers.
- **Regional inclusion:** Supporting linguistic diversity in Sudurpashchim.

---

## 🚀 Future Vision

Our long-term vision is to develop Bihana Bazaar into a comprehensive agricultural ecosystem.

Potential expansions include:

- Real telephone-network integration for automated calls to ordinary keypad phones.
- Scheduled AI calls to registered farmers.
- More regional and local languages.
- Agricultural demand and price analysis.
- Weather-based agricultural information.
- Transportation and delivery coordination.
- Digital payments and transaction management.
- Expansion to agricultural markets throughout Nepal.

---

## 🛠️ Project Technology

| Component | Technology |
|---|---|
| Voice communication | WebRTC |
| Connectivity | TURN server API |
| Conversational intelligence | AI integration |
| User interfaces | Web-based applications |
| Infrastructure | Cloud-based deployment |

*The technology table lists the confirmed components. Additional implementation dependencies should be documented alongside the source code.*

---

## 🌄 Our Philosophy

We believe that technology should adapt to human beings, not force human beings to adapt to technology.

A farmer should not need to understand artificial intelligence, own an expensive smartphone, or know how to navigate an application to benefit from modern innovation.

Someone who has spent their entire life growing food deserves access to the same technological opportunities as someone sitting behind a computer.

**Our goal is not simply to digitize agricultural markets. It is to make the digital economy accessible to the people who feed it.**

---

## 🔗 Explore Bihana Bazaar

| Platform | Access |
|---|---|
| AI Caller | [Open Caller](https://caller.bihanabajar.mpb.com.np/) |
| Marketplace | [Open Marketplace](https://marketplace.bihanabajar.mpb.com.np/) |
| Operator Dashboard | [Open Dashboard](https://operator.bihanabajar.mpb.com.np/) | password:manojprashadbhatta
| Developer / Organization | [MPB](https://mpb.com.np/) |

### About the Project

**Project Name:** Bihana Bazaar  
**Project Category:** Agricultural Technology / AgriTech  
**Hackathon:** UDAAN Youth in Digital Governance  
**Geographical Focus:** Sudurpashchim, Nepal  
**Developer:** Manoj Prashad Bhatta  
**Project Repository:** [GitHub](https://github.com/manoj-prashad-bhatta/bihana-bajar-UDAAN-Hackathon)  
**Developer Website:** [mpb.com.np](https://mpb.com.np/)

---

<p align="center">
  <strong>🌄 BIHANA BAZAAR</strong>
  <br/>
  <em>Let the Market Reach the Farmer.</em>
  <br/><br/>
  Built with a vision for farmers, communities, and a more inclusive digital future.
</p>
