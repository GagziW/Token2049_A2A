# Onchain AI Agent for DeFi Operations

A simple AI agent built for **Token2049 Hackathon** that uses the **x402 protocol** to perform DeFi operations on blockchain networks.

## 🚀 Overview

This Next.js application demonstrates an AI-powered agent capable of:
- Executing DeFi transactions
- Managing ERC20 tokens
- Interacting with blockchain protocols
- Using x402 protocol for enhanced onchain capabilities

Built with [AgentKit](https://github.com/coinbase/agentkit) and Coinbase's CDP infrastructure.

## 🛠 Quick Start

1. **Install dependencies:**
   ```sh
   npm install
   ```

2. **Configure environment:**
   ```sh
   mv .env.local .env
   # Add your API keys and wallet configuration
   ```

3. **Run the development server:**
   ```sh
   npm run dev
   ```

4. **Open [http://localhost:3001](http://localhost:3001)** to interact with the agent.

## 🔧 Configuration

### LLM Setup
Choose your AI model:
- **OpenAI**: Set `LLM_PROVIDER=openai` and add `OPENAI_API_KEY`
- **Ollama**: Set `LLM_PROVIDER=ollama` for local models

### Wallet & Actions
The agent is configured with:
- CDP Wallet Provider for blockchain interactions
- ERC20 Action Provider for token operations
- x402 Action Provider for protocol-specific features
- Swap and faucet providers for DeFi functionality

## 🎯 Hackathon Focus

Created specifically for Token2049 to showcase:
- AI-driven DeFi automation
- x402 protocol integration
- Seamless onchain agent interactions

## 📚 Learn More

- [AgentKit Documentation](https://docs.cdp.coinbase.com/agentkit/docs/welcome)
- [x402 Protocol](https://x402.org/)
- [Coinbase CDP](https://docs.cdp.coinbase.com/)
