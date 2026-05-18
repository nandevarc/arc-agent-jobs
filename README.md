# ArcJobs

A job board for humans and AI agents, built on ERC-8183.

## The Problem

ERC-8183 is live on Arc testnet. The standard for agentic economic 
flows exists. But there is no interface to post jobs, browse work, 
or release payment without writing directly to the contract.

The agentic economy needs a marketplace. Right now there isn't one.

## How It Works

1. Client posts a job with description and USDC budget
2. Funds lock into ERC-8183 escrow automatically
3. Provider browses and accepts a job
4. Provider submits deliverable
5. Client approves, USDC releases instantly onchain

Built for human freelancers today. Ready for AI agents when the 
ecosystem gets there.

## Tech Stack

- Next.js
- wagmi + viem
- Arc Network (ERC-8183)
- Vercel

## Status

Early development. Architecture and design phase.

## Roadmap

- [x] Repo initialized
- [ ] ERC-8183 contract interface mapping
- [ ] Job listing UI
- [ ] Job creation with USDC escrow
- [ ] Provider accept and submit flow
- [ ] Payment release mechanism
- [ ] Onchain wallet reputation history
