# 📊 Blockchain-based Group Lending Circles

Welcome to a revolutionary platform for managing group lending circles on the blockchain! This project uses the Stacks blockchain and Clarity smart contracts to create an immutable ledger for community-based lending, automating contributions, loan disbursements, repayments, and penalties. It's designed to reduce default risks in rural areas by enforcing transparency, group accountability, and automated rules—empowering underserved communities with fair access to microfinance without intermediaries.

## ✨ Features

🔄 Form and manage lending groups with secure membership  
💰 Automate periodic contributions and loan rotations  
📅 Schedule and enforce repayment timelines  
⚖️ Apply penalties for defaults to minimize risks  
🗳️ Enable group voting for key decisions  
🔍 Provide transparent auditing of all transactions  
🚀 Immutable records to build trust and prevent fraud  
📈 Track group performance and member credit scores  

## 🛠 How It Works

This project leverages 8 smart contracts written in Clarity to handle different aspects of the lending circle. Here's a high-level overview:

### Smart Contracts Overview
1. **GroupFactory.clar**: Creates new lending groups with customizable parameters like group size, contribution amount, and cycle duration.  
2. **Membership.clar**: Manages member onboarding, verification, and expulsion. Ensures only approved members can participate.  
3. **ContributionTracker.clar**: Automates and records periodic contributions from members, locking funds until the cycle completes.  
4. **LoanDispatcher.clar**: Handles loan requests and disbursements in a rotating schedule, ensuring fair turn-based access.  
5. **RepaymentEnforcer.clar**: Monitors repayment deadlines and automatically processes payments or triggers penalties.  
6. **PenaltyManager.clar**: Calculates and applies penalties for late payments or defaults, redistributing funds to compliant members.  
7. **VotingMechanism.clar**: Allows members to vote on changes like extending cycles or removing defaulters.  
8. **AuditLedger.clar**: Provides read-only access to all transaction history for transparency and dispute resolution.  

**For Group Organizers**  
- Deploy the GroupFactory contract to create a new circle.  
- Invite members via Membership contract (e.g., call `add-member` with STX address and verification details).  
- Set up contributions using ContributionTracker (e.g., `submit-contribution` with amount).  

**For Members**  
- Join a group and start contributing.  
- Request a loan when it's your turn via LoanDispatcher.  
- Make repayments through RepaymentEnforcer—automation ensures funds are deducted if escrowed.  
- Vote on proposals using VotingMechanism for democratic control.  

**Risk Reduction in Rural Areas**  
In regions with limited banking, this system uses blockchain's immutability to log every action, reducing defaults through social pressure (visible records) and automated penalties (e.g., loss of future loans). No central authority needed—everything runs on-chain for trustless operation.

## 🚀 Getting Started

1. Install the Stacks CLI and set up a local dev environment.  
2. Deploy the contracts in sequence starting with GroupFactory.  
3. Interact via Clarity functions—e.g., `register-group (group-id u1) (contribution-amount u100)`.  
4. Test with sample cycles to simulate rural lending scenarios.

This setup solves real-world financial exclusion by making group lending efficient, secure, and scalable!